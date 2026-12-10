# AGENTS.md — AI Agent & Engineering Contract

This file defines the mandatory operational rules, repository topology, architectural invariants, and verification commands for any AI agent or engineer working in this repository.

---

## 1. Mandatory Reading Order

Before planning changes, debugging runtime issues, or porting patches from external sources, read the engineering suite in this order:

1. [`AGENTS.md`](AGENTS.md) *(this contract — invariants, remotes, file map, verification gates)*
2. [`HANDOFF.md`](HANDOFF.md) *(current state, ADRs, risk register, failure playbook, roadmap)*
3. [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) *(runtime flow, bootstrap protocol, JNI/JVMTI bridge, Lunar 1.8.9 fix, `VapeService`)*
4. [`docs/BUILD_AND_RELEASE.md`](docs/BUILD_AND_RELEASE.md) *(Gradle/CMake/MSVC DAG, obfuscation, GitHub Actions, release mirroring)*
5. [`docs/RESEARCH_AND_SOURCES.md`](docs/RESEARCH_AND_SOURCES.md) *(verified fork lineage, code-symbol fingerprints, porting protocol, OneClient/Ornithe blueprint)*

---

## 2. Repository Topology & Backup Policy

| Remote / Repo | URL | Visibility | Role & Policy |
| :--- | :--- | :--- | :--- |
| **`origin`** | `https://github.com/Akramx15/Vape-v4-lunar.git` | `PRIVATE` | **Canonical source of truth & disaster-recovery backup.** Standalone non-fork repo. Always sync `main`, `lunar-fix`, tags, and Releases here. |
| **`public`** | `https://github.com/Akramx15/Vape-v4.git` | `PUBLIC` | **Public showcase & free cloud CI/Release runner host.** Fork in the public network; never rely on it as the sole backup. |
| **`upstream`** | `https://github.com/RSSeeker/Vape-v4.git` | `HTTP 451` | **Blocked on GitHub (`Repository access blocked`, verified `2026-12-10`).** Keep remote configured for git history reference only; do not assume `git fetch upstream` will succeed. |

### Git Branching Discipline
- **`main`**: Clean default release branch matching tested commits (`d383cb2` / `v4.21.63-lunar` baseline). Fast-forward `main` from `lunar-fix` only after verification.
- **`lunar-fix`**: Active integration branch containing all fork customizations rebased on top of `v4.21.63` (`a4d592e`).
- Both `main` and `lunar-fix` must stay synchronized across `origin` (private) and `public`.

---

## 3. Seven Non-Negotiable Engineering Invariants

Do not violate any of the following constraints without updating both the affected build/test gates and documentation:

1. **Java Toolchain, Target Bytecode, & Gradle Pin**
   - Gradle is strictly pinned to **`8.8`** in [`settings.gradle`](settings.gradle).
   - Compilation uses **JDK 17** toolchain, while [`gradle.properties`](gradle.properties) pins `targetRelease=8` (classfile major version `<= 52`) for MC `1.7.10`/`1.8.9`/`1.12.2` compatibility.
   - `verifyInjectionPayload` in [`build.gradle`](build.gradle) fails the build if any class exceeds major `52` or required runtime packages/classes are missing.
   - Native compilation requires **JDK 8 JNI/JVMTI headers** passed via `-PnativeJavaHome`.

2. **Build-Time Obfuscation Whitelist Coupling**
   - Local builds default to obfuscating `gg/vape.*` (except `gg/vape/shaded/**`) into random 16-character package/class names and writing `build/rename-mapping.txt`.
   - Three classes are whitelisted by exact internal name in [`build.gradle`](build.gradle) because native C/JVMTI or runtime ASM lookups reference them directly:
     - `gg/vape/runtime/NativeBridge`
     - `gg/vape/runtime/ForgePayloadClassLoader`
     - `gg/vape/event/impl/EventRenderWorldPassExecutorDrain`
   - Never rename or move those three classes without updating [`build.gradle`](build.gradle) and native callers (`native_bridge.c` / `dllmain.c`).

3. **Native CMake & Compiler Constraints ([`native/CMakeLists.txt`](native/CMakeLists.txt))**
   - Windows x64 MSVC toolchain only (`CMAKE_SIZEOF_VOID_P == 8`, `MSVC`).
   - `reflective_loader.c` executes prior to IAT resolution and **must retain `/GS-`** (`COMPILE_OPTIONS "/GS-"`). Removing `/GS-` introduces `__security_cookie` faults during manual mapping.
   - `Vape421LoaderGui` **must keep `file(GLOB CONFIGURE_DEPENDS)`** rather than listing `.cpp` files inline inside `add_executable()` alongside `configure_file()`-generated `.rc` files (workaround for a CMake 4.3 Visual Studio generator bug that misclassifies `.cpp` as `<None>`).

4. **Packed Bootstrap Wire Contract ([`native/loader_bootstrap.h`](native/loader_bootstrap.h))**
   - `Vape421BootstrapV2` uses `#pragma pack(push, 1)` and has a compile-time static assertion (`Vape421BootstrapV2_size_must_be_424`) requiring `sizeof(Vape421BootstrapV2) == 424`.
   - Any layout edit must update both the injector side (`injection_coordinator.cpp` / `controller_model.cpp`) and DLL side (`loader_bootstrap.c` / `dllmain.c`) atomically.

5. **Lunar 1.8.9 OptiFine/Genesis Identity Guard**
   - In [`native/native_bridge.c`](native/native_bridge.c), `class_data_matches_target` and `g_capture_class_name_matched` prevent multi-stage `ClassFileLoadHook` pipelines (such as Lunar 1.8.9 Genesis + OptiFine) from letting obfuscated pre-transform bytes (`avp`, `pk`) overwrite matched runtime class bytes.
   - In [`src/main/java/gg/vape/mapping/BytecodeClassPool.java`](src/main/java/gg/vape/mapping/BytecodeClassPool.java), `ensureRuntimeClassPath` eagerly inserts runtime bytecode for `net.minecraft.*` classes before Javassist resolves stale cached paths.
   - Preserving both halves is mandatory for Lunar 1.8.9 compatibility.

6. **Fork Defaults, String Tests, & Clean-Room Hygiene**
   - **Default language:** English (`ClientSettings.java`, `PublicProfileSettings.java`, `loader_strings.cpp`).
   - **Default ClickGUI keybind:** `INSERT` (`ClientSettingsGuiBindBendable.java`, `loader_strings.cpp`).
   - **Loader auto-inject default:** Off (`enabled = 0` / `autoInjectEnabled_{false}`) from `v4.21.63`, while window discovery (`containsGameWindowKeyword` in `native/loader_gui/controller_model.cpp`) detects `minecraft`, `lunar`, `feather`, and `oneclient`.
   - Whenever fallback language behavior changes in `loader_strings.cpp`, keep [`native/tests/loader_strings_test.cpp`](native/tests/loader_strings_test.cpp) aligned so `ctest` (`Vape421LoaderStrings`) stays green.
   - Maintain clean-room hygiene: never reintroduce third-party fork strings such as `Inevitable` or `Soulbound` when porting external fixes.

7. **Binary & Workspace Hygiene**
   - Never commit `.exe`, `.dll`, `.jar`, `.vapeclient/`, or `build/` outputs into git.
   - Ship binaries exclusively through `.github/workflows/release.yml` -> GitHub Releases.
   - Respect `.gitignore` exclusions (`signing/dist/`, `.signing/`, `docs/reverse/*.exe`, `.vapeclient/`).

---

## 4. High-Signal File Map

| Area | Path | Responsibility |
| :--- | :--- | :--- |
| **Build & Obfuscation** | [`build.gradle`](build.gradle) | Toolchain (`targetRelease=8`), source quality checks, Shadow JAR, ASM obfuscation, CMake/signing orchestration |
| **Native Injector & DLL** | [`native/dllmain.c`](native/dllmain.c) | Entry point, single-instance guard, RCDATA `421` JAR extraction, `.vapeclient\` root resolution, JVM bootstrap thread |
| **Reflective Mapping** | [`native/reflective_loader.c`](native/reflective_loader.c), [`native/manual_map.h`](native/manual_map.h) | Manual-map PE loader (`/GS-`), section mapping, relocations, imports, duplicated bootstrap handles |
| **JVMTI / JNI Bridge** | [`native/native_bridge.c`](native/native_bridge.c), [`native/vape421_native.h`](native/vape421_native.h) | `RegisterNatives` surface (`scb`, `gcb`, `gfb`, `trs`, `inv`, `gat`, etc.), Lunar class-identity check, Badlion retention |
| **Bootstrap Handshake** | [`native/loader_bootstrap.c`](native/loader_bootstrap.c), [`native/loader_bootstrap.h`](native/loader_bootstrap.h) | `Vape421BootstrapV2` shared memory/handles, token command `0x269`, stage progress `0x25c`, completion `0x25e` |
| **GUI Loader** | [`native/loader_gui/controller_model.cpp`](native/loader_gui/controller_model.cpp), [`injection_coordinator.cpp`](native/loader_gui/injection_coordinator.cpp), [`local_controller_service.cpp`](native/loader_gui/local_controller_service.cpp), [`loader_strings.cpp`](native/loader_gui/loader_strings.cpp) | Process discovery (`Minecraft`/`Lunar`/`Feather`/`OneClient`), embedded DLL RCDATA `422` extraction, loopback controller, i18n tables |
| **Java Entry & Runtime** | [`src/main/java/gg/vape/Vape.java`](src/main/java/gg/vape/Vape.java), [`src/main/java/gg/vape/runtime/NativeBridge.java`](src/main/java/gg/vape/runtime/NativeBridge.java) | Client lifecycle, runtime/version detection (Vanilla/Forge/NeoForge/Fabric/Badlion), mapping orchestration |
| **Classpool & Mappings** | [`src/main/java/gg/vape/mapping/BytecodeClassPool.java`](src/main/java/gg/vape/mapping/BytecodeClassPool.java), [`PrimaryMappingTaskSet.java`](src/main/java/gg/vape/mapping/PrimaryMappingTaskSet.java) | Runtime bytecode injection into Javassist pool, hook registration (`26.2` `ThreadBoundCallbackMappingTask`) |
| **Persistence & Service** | [`src/main/java/gg/vape/config/ProfileDataRetention.java`](src/main/java/gg/vape/config/ProfileDataRetention.java), [`src/main/java/gg/vape/manager/ModManager.java`](src/main/java/gg/vape/manager/ModManager.java), [`src/main/java/gg/vape/service/VapeServiceLauncher.java`](src/main/java/gg/vape/service/VapeServiceLauncher.java) | Cross-version config retention, case-insensitive state lookup, embedded HTTP (`8080`) + Zeus (`8091`) service |
| **CI & Release** | [`.github/workflows/ci.yml`](.github/workflows/ci.yml), [`.github/workflows/release.yml`](.github/workflows/release.yml) | Cloud `windows-latest` Java/native builds, `ctest`, artifact uploads, GitHub Releases publishing |

---

## 5. Standard Verification & Release Commands

### Local Verification (Windows x64 with JDK 17, JDK 8, VS 2022, CMake 3.21+)
```powershell
# 1. Compile Java, verify source recovery quality, and validate Java 8 bytecode + payload structure
.\gradlew.bat clean build verifyInjectionPayload -PnoObfuscation --stacktrace

# 2. Build full native bundle (Vape-v4.21.*.exe + Vape-v4.21Native.dll) into build/injection/
.\gradlew.bat prepareInjectionBundle -PnoObfuscation -PtargetRelease=8 -PnativeJavaHome="C:\Program Files\Java\jdk1.8.0_301" --stacktrace

# 3. Run all native unit tests (bootstrap + loader strings)
ctest --test-dir build/native -C Release --output-on-failure
```

### Cloud Release & Dual-Repo Sync
```powershell
# Push branches & new tag to both remotes (push tag BEFORE triggering release.yml)
git push public main lunar-fix
git push origin main lunar-fix
git push public v4.21.63-lunar
git push origin v4.21.63-lunar

# Trigger release workflow on public repo (runs gradlew + ctest on windows-latest)
gh workflow run release.yml -R Akramx15/Vape-v4 --ref main -f tag=v4.21.63-lunar
gh release view v4.21.63-lunar -R Akramx15/Vape-v4 --json tagName,assets,url
```

See [`docs/BUILD_AND_RELEASE.md`](docs/BUILD_AND_RELEASE.md) for the complete mirroring procedure to `Akramx15/Vape-v4-lunar`.
