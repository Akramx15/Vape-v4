# System Architecture (`Vape v4.21 — Lunar & English Edition`)

This document describes the end-to-end runtime, injection, JNI/JVMTI bridging, Java bytecode instrumentation, persistence, and embedded service architecture of the repository.

---

## 1. High-Level Runtime Flow

The deliverable is a two-stage Windows x64 application packaged into a single executable (`Vape-v4.21.63.exe`):

1. **Stage 1 — GUI / CLI Loader (`Vape421LoaderGui`)**: Discovers 64-bit Java processes hosting compatible Minecraft windows (`Minecraft`, `Lunar`, `Feather`, `OneClient`), starts a local loopback controller socket (`LocalControllerService`), stages the `424`-byte `Vape421BootstrapV2` block, and injects `Vape-v4.21Native.dll` into the target JVM via reflective manual mapping (or `CreateRemoteThread` + `LoadLibraryW` fallback).
2. **Stage 2 — Native Bridge & Recovered Java Client (`Vape421Native` + Embedded JAR)**: Initializes JVMTI, extracts the embedded injection JAR (`RCDATA 421`) into `<exe>\.vapeclient\Vape-v4.21Recovery\`, starts the loopback HTTP (`8080`) + Zeus TCP (`8091`) `VapeService` daemon, detects the Minecraft version/loader runtime, registers native callbacks on `gg.vape.runtime.NativeBridge`, retransforms target Minecraft classes via Javassist + ASM, and activates the in-game ClickGUI (`INSERT` keybind by default).

```mermaid
flowchart TD
    EXE["Vape-v4.21.63.exe (Win32 x64 Loader)"] -->|"Check external DLL first"| EXT{"External Vape-v4.21Native.dll beside EXE?"}
    EXT -->|"Yes"| DLLSRC["Use External DLL on Disk"]
    EXT -->|"No"| RCDATA422["Extract RCDATA 422 to .vapeclient/Vape-v4.21Recovery"]
    DLLSRC --> INJECT["InjectionCoordinator (Manual-Map Reflective Loader)"]
    RCDATA422 --> INJECT
    INJECT -->|"On manual-map failure"| FALLBACK["Fallback: CreateRemoteThread + LoadLibraryW"]
    INJECT -->|"Primary stealth path"| JVM["Target 64-bit Minecraft JVM"]
    FALLBACK --> JVM
    JVM -->|"DllMain -> Bootstrap Thread"| RCDATA421["Extract RCDATA 421 Payload JAR to .vapeclient"]
    RCDATA421 --> JVMTI["Initialize JVMTI + RegisterNatives on NativeBridge"]
    JVMTI --> SVC["Start Embedded VapeService (HTTP 8080 + Zeus 8091)"]
    JVMTI --> DETECT["Detect Runtime (Vanilla / Forge / NeoForge / Fabric / Badlion / Lunar)"]
    DETECT --> MAP["PrimaryMappingTaskSet + BytecodeClassPool Retransform"]
    MAP --> VAPE["Vape.initializeManagers -> In-Game ClickGUI (INSERT)"]
```

---

## 2. Bootstrap & Token Handoff Sequence

To preserve upstream compatibility while running completely offline without external authentication servers, the loader and DLL coordinate through `LocalControllerService` (loopback TCP), the packed `424`-byte `Vape421BootstrapV2` structure, and binary controller opcodes:

```mermaid
sequenceDiagram
    participant CM as ControllerModel
    participant LCS as LocalControllerService
    participant IC as InjectionCoordinator
    participant RL as Vape421ReflectiveLoader
    participant DLL as dllmain.c / loader_bootstrap.c
    participant NB as NativeBridge.java / VapeServiceLauncher

    CM->>CM: autoLoginToService (anonymous loopback token)
    CM->>LCS: start(accessToken, cacheEnabled, firstRun)
    LCS-->>CM: Bound loopback controllerPort
    CM->>IC: injectReflectiveDll(pid, dllPath, dir, jarPath, dupHandles)
    IC->>RL: Write raw image + Vape421ManualMapParams + duplicated bootstrap handles
    RL->>RL: Map sections, apply relocations, resolve imports (/GS- safe)
    RL->>DLL: Stage g_vape_manual_map_params & invoke DllMain
    DLL->>NB: Bootstrap thread loads RCDATA 421 JAR via Client thread ClassLoader
    DLL->>LCS: Command 0x269 (Fetch 48-hex access token for gat())
    LCS-->>DLL: Access token
    NB->>NB: VapeServiceLauncher.prepareLocalAccess(token)
    loop Initialization Progress
        NB->>DLL: NativeBridge.trs(step)
        DLL->>LCS: Command 0x25c (Progress step update)
    end
    NB->>DLL: Startup finished / fatal error
    DLL->>LCS: Command 0x25e (Completion / Failure ACK)
    LCS-->>CM: Transition Loader UI to Finished Loading
```

### Wire & Protocol Constants
- **Bootstrap struct (`native/loader_bootstrap.h` & `native/loader_gui/loader_bootstrap.h`)**:
  - `VAPE421_BOOTSTRAP_MAGIC = 0x54423456`
  - `VAPE421_BOOTSTRAP_VERSION = 2`
  - Compile-time check `Vape421BootstrapV2_size_must_be_424` enforces exact `424`-byte packed alignment across C and C++ translation units.
- **Standalone CLI mode (`-nogui [pid]`)**: Skips `LocalControllerService`; native `gat()` returns sentinel `"0"`, and `VapeServiceLauncher` runs in standalone local mode.

---

## 3. Native Layer Architecture (`native/` & `native/loader_gui/`)

### Core DLL & Reflective Bootstrap (`native/`)

| File(s) | Responsibility |
| :--- | :--- |
| [`native/dllmain.c`](../native/dllmain.c) | DLL entry point, `g_single_instance_mutex` double-injection guard, `Vape421ManualMapParams` handoff, `.vapeclient\` root path resolution (never touches `%TEMP%`), RCDATA `421` JAR extraction, JVM discovery & `NativeBridge.start()` invocation. |
| [`native/reflective_loader.c`](../native/reflective_loader.c), [`manual_map.h`](../native/manual_map.h) | Self-contained manual-map PE loader compiled with `/GS-`. Maps sections, processes relocations, resolves IAT using caller-supplied Win32 function pointers (`Vape421ManualMapApi`), populates `g_vape_manual_map_params`, and transfers duplicated `bootstrap_mapping` / `bootstrap_ack` handles so zero named `Local\Vape421.*` kernel objects are needed during manual mapping. |
| [`native/loader_bootstrap.c`](../native/loader_bootstrap.c), [`loader_bootstrap.h`](../native/loader_bootstrap.h) | Reads `Vape421BootstrapV2`, exchanges controller socket commands (`0x269`, `0x25c`, `0x25e`), and exposes `vape_loader_access_token()` / `vape_loader_report_progress()`. |
| [`native/native_bridge.c`](../native/native_bridge.c), [`vape421_native.h`](../native/vape421_native.h) | JVMTI initialization (`can_retransform_classes`, `can_retransform_any_class`, `ClassFileLoadHook`), `RegisterNatives` registration, Lunar 1.8.9 bytecode identity matching, Badlion 1.8.9 definition persistence, LWJGL 2 `WindowsDisplay.nUpdate` hook, and LWJGL 3 `GWLP_WNDPROC` window subclassing. |
| [`native/injector.c`](../native/injector.c) | Legacy/console injection support and CLI window selector (`-nogui`). |
| [`native/payload.rc.in`](../native/payload.rc.in), [`embed_dll.cmake`](../native/embed_dll.cmake) | Embeds `*-injection.jar` into `Vape-v4.21Native.dll` (`RCDATA 421`) and embeds `Vape-v4.21Native.dll` into `Vape-v4.21.*.exe` (`RCDATA 422`). |

### Windows GUI Loader (`native/loader_gui/`)

| File(s) | Responsibility |
| :--- | :--- |
| [`native/loader_gui/main.cpp`](../native/loader_gui/main.cpp) | Application entry dispatching either `-nogui` console injection or frameless Win32/GDI+ GUI mode. |
| [`native/loader_gui/controller_model.cpp`](../native/loader_gui/controller_model.cpp), [`.h`](../native/loader_gui/controller_model.h) | Enumerates Java processes + visible window titles matching `containsGameWindowKeyword` (`minecraft`, `lunar`, `feather`, `oneclient`); extracts embedded RCDATA `422` DLL (unless an external `Vape-v4.21Native.dll` exists beside the EXE); manages `auto.preference` (`autoInjectEnabled_` defaults `false` per `v4.21.63`). |
| [`native/loader_gui/controller_ui.cpp`](../native/loader_gui/controller_ui.cpp), [`.h`](../native/loader_gui/controller_ui.h) | Custom frameless GDI+ rounded-corner renderer, custom minimize/close buttons, settings flyout, progress stages, and error screen with diagnostic copy button. |
| [`native/loader_gui/injection_coordinator.cpp`](../native/loader_gui/injection_coordinator.cpp), [`.h`](../native/loader_gui/injection_coordinator.h) | Acquires `SeDebugPrivilege`, reads PE exports from target DLL, duplicates bootstrap handles, executes remote reflective mapping thread (with automatic `LoadLibraryW` fallback). |
| [`native/loader_gui/local_controller_service.cpp`](../native/loader_gui/local_controller_service.cpp), [`.h`](../native/loader_gui/local_controller_service.h) | Multi-threaded loopback WinSock server tracking injection stages, completion, and errors. |
| [`native/loader_gui/loader_strings.cpp`](../native/loader_gui/loader_strings.cpp), [`.h`](../native/loader_gui/loader_strings.h) | Dual localization tables (`kChinese` / `kEnglish`), parsing `<exe>\.vapeclient\config.json` (`settings.otherData -> Language`) with **English default fallback** for missing/unrecognized configs. |

### Runtime On-Disk Storage Layout

All runtime state is isolated inside a hidden folder next to the executable (zero `%TEMP%` pollution):

```text
<exe_dir>/
  Vape-v4.21.63.exe
  Vape-v4.21Native.dll               # Optional override
  .vapeclient/                       # Hidden directory created by loader/DLL
    Vape-v4.21Recovery/              # Extracted DLL (if embedded) + product JAR
    log/                             # vape421-native-<pid>-<timestamp>.log
    scripts/                         # Rhino 1.7.15 scripts + data/ storage
    config.json                      # Client settings, keybinds, profiles, friends, frames
    vape-service.json                # Embedded VapeService accounts/profiles/social state
    auto.preference                  # Optional auto-inject opt-in ("0" or "1")
    cache.preference                 # Cache toggle
    extension.log                    # Script engine load & runtime log
```

---

## 4. JNI / JVMTI Bridge & Class Instrumentation Pipeline

`vape_register_native_bridge` in `native/native_bridge.c` binds **16 native methods** onto `gg.vape.runtime.NativeBridge`:

- **Core JVMTI / Bytecode (`sample.dll` parity):** `scb(Class, byte[]): int` (`RedefineClasses`), `gcb(Class): byte[]` (`RetransformClasses` capture), `gfb(String): byte[]` (resource read from target ClassLoader), `trs(int)` (progress + LWJGL 2/3 input hook at step `23`), `inv(Method, Object, Object[]): Object`.
- **Win32 Input & OS Helpers:** `smd(int, int)` (mouse synthesis to `LWJGL`/`LWJGL3`/`GLFW30`), `gks(int): short` (`GetAsyncKeyState`), `gkn(long): String` (`GetKeyNameTextA`), `mvk(int, int): int` (`MapVirtualKeyA`), `cpy(String)` (clipboard write).
- **Product Token Native:** `gat(): String` (returns `vape_loader_access_token()`).
- **Safe Legacy Stubs:** `dsv2`, `ss_2`, `mfv2`, `ss`, `sce`.
- **Native-to-Java Input Callbacks:** `NativeBridge.om(int, long, long): boolean` and `NativeBridge.wh(long): void`.

### Class Capture & Retransformation Safeguards

```mermaid
flowchart LR
    REQ["PrimaryMappingTaskSet requests net.minecraft.* class"] --> POOL["BytecodeClassPool.ensureRuntimeClassPath"]
    POOL -->|"Cache miss or runtime path needed"| GCB["NativeBridge.gcb(Class)"]
    GCB --> JVMTI["JVMTI RetransformClasses"]
    JVMTI --> HOOK["class_file_load_hook (native_bridge.c)"]
    HOOK -->|"Lunar 1.8.9 Guard"| MATCH{"class_data_matches_target?"}
    MATCH -->|"Exact JVM class signature match"| SAVE["Capture Bytes & Lock g_capture_class_name_matched = 1"]
    MATCH -->|"Pre-transform obfuscated avp/pk stage"| DROP{"Already have matched bytes?"}
    DROP -->|"Yes"| IGNORE["Skip Overwrite"]
    DROP -->|"No (fallback)"| TEMP["Temporary Capture Until Matched Stage Arrives"]
    SAVE --> JAVASSIST["Javassist CtClass Transform + ASM Patching"]
    JAVASSIST --> SCB["NativeBridge.scb(Class, newBytes) -> RedefineClasses"]
    SCB -->|"If Badlion 1.8.9"| RETAIN["update_persisted_class retains gg/vape callbacks against re-transformation"]
```

#### Why the Lunar 1.8.9 Fix Works
1. **Native side (`native/native_bridge.c`):** On Lunar 1.8.9 (`Genesis` + `OptiFine`), `RetransformClasses` triggers multiple `ClassFileLoadHook` invocations per class. Earlier stages can expose obfuscated constant-pool `this_class` names (e.g., `pk` instead of `net/minecraft/entity/Entity`, `avp` instead of `net/minecraft/client/gui/Gui`), breaking downstream hooks like `Task 4: EntityRendererEventMappingTask`. `class_data_matches_target` parses the JVM classfile constant pool (`CAFEBABE` -> `CONSTANT_Utf8` + `CONSTANT_Class` -> `this_class`) and compares it directly with `JVMTI GetClassSignature(target)`. Once a matched classfile is captured (`g_capture_class_name_matched = 1`), no pre-transform obfuscated stage may overwrite it.
2. **Java side (`src/main/java/gg/vape/mapping/BytecodeClassPool.java`):** `ensureRuntimeClassPath` checks `net.minecraft.*` lookups in `get()` / `getOrNull()`, retrieves fresh runtime bytecode via `MappingClassBytecodeResolver`, clears stale cached `CtClass` definitions (`removeCached`), and inserts `ByteArrayClassPath` before Javassist compiles hooks.
3. **Badlion 1.8.9 complement (`native_bridge.c`):** When `detect_badlion_189_runtime()` (`ave` + `net/badlion/*`) is true, `update_persisted_class` stores redefined classes containing `gg/vape` callbacks and automatically resupplies them if Badlion's transformer attempts to wipe Vape callbacks on subsequent class reloads.

---

## 5. Java Runtime Layer (`src/main/java/gg/vape/`)

| Package(s) | Responsibility |
| :--- | :--- |
| `gg.vape.Vape` | Root singleton, manager initialization (`initializeManagers`), shutdown hooks, client version & lifecycle. |
| `gg.vape.runtime` | `NativeBridge` (runtime detection, version/mapping dispatch, LWJGL/GLFW callbacks), `ForgePayloadClassLoader`. |
| `gg.vape.mapping`, `gg.vape.reflect`, `gg.vape.asm` | `BytecodeClassPool`, `PrimaryMappingTaskSet`, ASM/Javassist transformers, per-version mapping tables (`Vanilla*`, `Forge*`, `NeoForge*`, `Fabric*`, `Badlion189Mappings`). |
| `gg.vape.event`, `gg.vape.compat` | Event bus, world/render/tick dispatchers (`EventRenderWorldPassExecutorDrain`), mod compatibility shims (e.g., `WalksyLib`, `Ixeris`, `OptiFine`). |
| `gg.vape.module`, `gg.vape.combat`, `gg.vape.movement`, `gg.vape.rotation` | Feature modules (including `TellyBridgeScaffoldMode`, `AimAssist`, `BedPlates`, `BedBreaker`, `ItemESPGroup`, `MotionBlur`), client settings (`ClientSettings`, `ClientSettingsGuiBindBendable` -> `INSERT`). |
| `gg.vape.config`, `gg.vape.sync`, `gg.vape.manager.client` | `Profile`, `ProfilesManager`, `LocalConfigStore`, `ProfileDataRetention`, `ConfigJsonUtils`, `SyncThread`, `ModManager`. |
| `gg.vape.service` | `VapeServiceLauncher`, `LegacyHttpServer`, `ZeusServer`, `FileStore`, `ServiceState`, `AccountRecord`. |
| `gg.vape.script` & `gg.vape.module.extension` | Embedded Mozilla Rhino `1.7.15` runtime (shaded to `gg.vape.shaded.org.mozilla`), script loader, in-game console, `onPostTick` / gameplay APIs. |
| `gg.vape.ui` | ClickGUI, HUD overlays, `FontSelector` (`noto.ttf` static subset + English/Chinese/French/Portuguese/Spanish resource bundles). |

---

## 6. Persistence & Embedded `VapeService` Architecture

To eliminate config resets, silent keybind loss, and remote account failures:

- **Decoupled Storage Files:**
  - `.vapeclient\config.json`: Local module states, values, keybinds, HUD frame positions, friends, and active profile selection.
  - `.vapeclient\vape-service.json`: Embedded server data managed by `FileStore` (accounts, synced profiles, social/party data).
- **Cross-Version Retention (`ProfileDataRetention.preserveUnknown`):**
  - When a profile is saved on an older or minimal version (e.g., MC `1.8.9` where `1.21+` modules like `AutoMace` / `Spear` are unavailable), `ProfileDataRetention` merges unrepresented modules, global values, `enabled` / `legit_enabled` states, and extra JSON fields from the previous snapshot instead of dropping them.
- **Case-Insensitive State Matching (`ConfigJsonUtils` + `ModManager`):**
  - `ModManager.applyEnabledModuleStates`, `applyHudModuleStates`, and `getProfileModules` resolve saved module names case-insensitively via `ConfigJsonUtils.getBooleanIgnoreCase`.
- **Loopback Service Isolation (`VapeServiceLauncher`):**
  - Starts daemon servers on `127.0.0.1:8080` (HTTP) and `127.0.0.1:8091` (Zeus TCP), probing up to `20` consecutive ports on conflict (`VAPE_BIND_ADDRESS`, `VAPE_HTTP_PORT`, `VAPE_ZEUS_PORT`, `VAPE_DATA_FILE` env overrides).
  - `prepareLocalAccess(token)` validates the `48`-char hex loader token and binds it **only** when `VAPE_ONLINE_BASE_URL` resolves to a loopback host (`127.0.0.1`, `localhost`, `::1`) matching the live local server port.

---

## 7. Embedded Script Engine (`Mozilla Rhino 1.7.15`)

- Interpreted mode (no runtime bytecode generation) relocated under `gg.vape.shaded.org.mozilla`.
- Scripts reside in `<exe>\.vapeclient\scripts\` (`<name>.json` + `<name>.js`), with persistent JSON storage in `scripts\data\` and errors logged to `.vapeclient\extension.log`.
- Built-in **Script Console** isolates its execution scope from script modules and enforces an instruction budget to abort infinite loops.
- **Trust Boundary:** Script execution is **not sandboxed** (`Packages.java.*` has full JVM/OS user permissions). Only load trusted scripts. See [`docs/scripting.md`](scripting.md).
