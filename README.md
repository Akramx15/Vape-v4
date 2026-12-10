# Vape v4.21 — Lunar & English Edition

> **Language:** English | [中文](README_ZH.md)
>
> **Download:** [Latest Release (EXE)](https://github.com/Akramx15/Vape-v4/releases/latest) | [All Releases](https://github.com/Akramx15/Vape-v4/releases)
>
> **Engineering Docs:** [Handoff](HANDOFF.md) | [Agent Contract](AGENTS.md) | [Architecture](docs/ARCHITECTURE.md) | [Build & Release](docs/BUILD_AND_RELEASE.md) | [Research & Sources](docs/RESEARCH_AND_SOURCES.md)
>
> **Upstream:** Based on [RSSeeker/Vape-v4](https://github.com/RSSeeker/Vape-v4) (originally recovered from `OpenVapeCN/OpenVape`).

A research/recovery build of Vape 4.21's Java layer and Windows x64 native JNI/JVMTI bridge, updated to upstream `v4.21.63` and customized with English defaults, `INSERT` ClickGUI binding, Lunar Client 1.8.9 & OneClient compatibility, TellyBridge stability fixes, and hardened persistence.

---

## Engineering Docs & Handoff

| Document | Audience | Contents |
| :--- | :--- | :--- |
| **[`HANDOFF.md`](HANDOFF.md)** | Maintainers & AI Agents | Current baseline (`v4.21.63-lunar`), ADRs (`001–007`), Risk Register (incl. upstream `HTTP 451`), diagnostics playbook, and roadmap. |
| **[`AGENTS.md`](AGENTS.md)** | AI Coding Agents | Repository topology (`origin` private backup vs `public` CI), 7 non-negotiable engineering invariants, file map, and verification commands. |
| **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)** | Systems Engineers | End-to-end runtime & token handoff diagrams, reflective manual-map DLL, JVMTI Lunar 1.8.9 identity guard, `ProfileDataRetention`, and `VapeService`. |
| **[`docs/BUILD_AND_RELEASE.md`](docs/BUILD_AND_RELEASE.md)** | Release & Build Engineers | Gradle `8.8` / CMake / MSVC x64 build DAG, obfuscation whitelist, `ctest`, GitHub Actions, and dual-repo Release mirroring runbook. |
| **[`docs/RESEARCH_AND_SOURCES.md`](docs/RESEARCH_AND_SOURCES.md)** | Researchers & Maintainers | Catalog of analyzed forks (`OpenVapeCN`, `TunxxVN`, `ldk252014`, `arsnexc`, `0n4u`, Codeberg mirrors), code-symbol search playbook, porting guide, and `OneClient`/`Ornithe` blueprint. |

---

## Download & Quick Start

| Artifact | Description |
| --- | --- |
| `Vape-v4.21.63.exe` | Single-file Windows x64 GUI loader (embeds the complete native DLL, Java payload, and icon) |
| `Vape-v4.21Native.dll` | Optional external native DLL (loaded preferentially if placed beside the `.exe`; otherwise the embedded copy is used) |

1. Download **`Vape-v4.21.63.exe`** from the [Latest Release](https://github.com/Akramx15/Vape-v4/releases/latest) page.
2. Start a 64-bit Minecraft instance (**Vanilla**, **Forge**, **Fabric**, **Lunar Client 1.8.9**, or **OneClient**).
3. Double-click `Vape-v4.21.63.exe`, select your Minecraft process, and click inject (no account login required).
4. Press **`INSERT`** in-game (default) to open the ClickGUI.

**Command-line mode:**

```powershell
# Inject directly into a known PID
.\Vape-v4.21.63.exe -nogui <pid>

# Interactive console process picker
.\Vape-v4.21.63.exe -nogui
```

> All dropped runtime files, logs, configs, scripts, and local service data are stored inside the hidden `.vapeclient` folder next to the `.exe`.

---

## Enhancements & Fixes in This Build

Built on top of upstream **`v4.21.63`** with the following additions:

- **Lunar Client 1.8.9 & OneClient Compatibility**: Ported native JNI/JVMTI bridge and `BytecodeClassPool` fixes for Lunar 1.8.9, plus loader window/process detection for `Minecraft`, `Lunar`, `Feather`, and `OneClient`.
- **English UI by Default**: Both the in-game ClickGUI/settings and the Windows GUI loader default to English (Chinese remains selectable).
- **`INSERT` Default ClickGUI Keybind**: Default menu toggle key changed from `Right Shift` to `INSERT`.
- **TellyBridge 1.8.9 Stability**: Ported landing and rotation stability fixes for Scaffold / TellyBridge on 1.8.9.
- **ItemESP & 26.2 UI Fixes**: Ported ItemESP and 26.2 mapping/UI fixes.
- **Hardened Config, Profile & Local Service Persistence**: Improved profile data retention, case-insensitive config key matching, and resilient saving for local configs and the embedded `VapeService` under `.vapeclient\`.
- **Upstream `v4.21.62` & `v4.21.63` Included**:
  - Fixed 1.21.11 NVIDIA driver crash caused by potion-effect icon off-screen readback.
  - Fixed `BedPlates` ESP depth occlusion and duplicate registration state-loss bug, plus `BedBreaker` overlay layering over vanilla GUIs.
  - Added `Always run` option to `AimAssist` and `onPostTick` callback to the scripting API.
  - Loader auto-inject defaults to off until enabled in settings (to avoid unexpected background injection).

---

## Disclaimer & Copyright

This is an **educational/research** reverse-engineering recovery project intended for software compatibility analysis and technical study.

- For educational, research, and authorized isolated-environment testing only.
- You **must already hold a legitimate Vape license** before using this project.
- Users are solely responsible for complying with local laws, software license terms, and server rules.
- Not affiliated with or endorsed by official Vape developers; does not guarantee behavior identical to the official product.

---

## Features

**GUI Loader**

- Custom frameless Windows x64 GDI+ GUI loader (`Vape v4`): process selector, injection progress, and completion screen.
- Skips remote login and cache prompts: authenticates against the embedded local loopback service and goes straight to process selection.
- **Optional external DLL**: if `Vape-v4.21Native.dll` sits next to the `.exe`, it is loaded preferentially; otherwise the embedded DLL is extracted to `.vapeclient\`.

**Injection**

- Uses **manual map** injection by default: writes the DLL image into the target JVM, maps sections, resolves imports, applies relocations/protections, and invokes the entry point without `LoadLibrary`.
- **Automatic fallback**: if any manual-map step fails, falls back automatically to `CreateRemoteThread` + `LoadLibraryW` for reliability.

**Motion Blur (`MotionBlur`)**

- HUD module under Display / Game providing frame-blend motion trail post-processing.
- Supports blur strength, speed adaptation, soft blur, frame-rate modulation, grayscale trail, and menu toggling across **1.17+ through 26.1** (Vanilla / Forge / NeoForge / Fabric).

**Embedded `VapeService`**

- Automatically starts local HTTP (`8080`) + Zeus TCP (`8091`) services inside the game so accounts, settings, profiles, friends, parties, and location sharing work locally without remote servers.
- Service state is stored in `.vapeclient\vape-service.json`, separated from `.vapeclient\config.json`. Automatically probes upward if default ports are busy.

**Script Extensions (Mozilla Rhino 1.7.15)**

- Loads custom JavaScript module scripts from `.vapeclient\scripts\`:
  ```text
  .vapeclient/
    scripts/
      example.json      module descriptor (required)
      example.js        script entry point
      mylib.js          additional scripts imported via load("mylib.js")
      data/             per-script storage JSON files
    extension.log       script load / runtime / error log
  ```
- Includes an in-game script console, hot reload (`Reload Scripts`), `storage` persistence, `after()` timers, `inv` / `world` / combat / movement APIs, and event callbacks (`onEnable`, `onDisable`, `onTick`, `onPostTick`, `onRender2D`, `onKeyPress`, `onChat`, `onAttack`, `onMove`, `onWorldChange`, `onPacketSend`, `onPacketReceive`).
- Full documentation: [`docs/scripting.md`](docs/scripting.md).

> **Security Warning:** Scripts are **not sandboxed**. Loaded Rhino scripts can access `Packages.java.*` with the permissions of the Minecraft process. Only run scripts you wrote or fully trust.

---

## Minecraft Compatibility

All target instances must use a **64-bit JVM**.

| Minecraft | Vanilla | Forge | Fabric |
| --- | :---: | :---: | :---: |
| 1.7.10 | ✓ | ✓ | - |
| 1.8.9 *(incl. Lunar / OneClient)* | ✓ | ✓ | - |
| 1.12.2 | ✓ | ✓ | - |
| 1.16.5 | △ Experimental | - | - |
| 1.20.1 | △ Experimental | △ Experimental | - |
| 1.21.1 | △ Experimental | △ Experimental | - |
| 1.21.10 | △ Experimental | △ Experimental | - |
| 1.21.11 | ✓ | ✓ | ✓ |
| 26.1.2 | ✓ | ✓ | ✓ |
| 26.2 | △ Experimental | △ Experimental | △ Experimental |

**Version notes:**

- **1.16.5**: Experimental adaptation; some mappings, static fields, and render modules may be incomplete.
- **1.20.1 / 1.21.1**: **Fabric is unsupported** due to Knot classloader isolation and SLF4J conflicts; use Forge or NeoForge instead.
- **1.21.10**: Experimental on Forge 60.x, NeoForge, and Vanilla; Fabric is unsupported.
- **26.1.2 & 26.2**: Inject **after entering a single-player world or multiplayer server**.
- **26.2 OpenGL Requirement**: Minecraft 26.2 introduced a Vulkan backend, whereas Vape renders via OpenGL and will crash (`"No context is current"`) or fail to open the GUI under Vulkan. Set Video Settings -> Graphics API to **OpenGL** (or set `preferredGraphicsBackend` to `"opengl"` in `options.txt`) and restart the game before injecting.

---

## Known Issues

**1.20.1 (Forge / NeoForge)**
- World text (`NameTags`, `ItemESP` labels, indicator/arrow distance text) is skipped when text-component bridges cannot be resolved.
- `StorageESP` (chest ESP) and `Search` block-entity tables are unavailable on 1.20.1.
- Potion and armor HUD icons gracefully skip rendering where `getBakedModel` / `getSpriteTexture` mappings differ.

**26.2 (Experimental)**
- The initial post-injection toast notification may show placeholder glyph boxes until ClickGUI is opened once.
- Some Fabric RT / overlay hooks may have minor positioning offsets.

---

## FAQ

### 1. The loader does not list my game
The loader discovers 64-bit Java processes whose visible window title contains `Minecraft`, `Lunar`, `Feather`, or `OneClient`. Wait until the game reaches the main menu and verify you are selecting the game PID rather than a launcher helper process.

### 2. The loader hangs after selecting a game process
Injecting twice into the same already-injected Minecraft process causes the loader to hang regardless of whether the first load succeeded. Fully close and restart Minecraft before injecting again.

### 3. The loader reports `Vape421Native.dll was not found beside the Loader`
If supplying an external `Vape-v4.21Native.dll`, make sure it is in the exact same directory as `Vape-v4.21.*.exe`.

### 4. Injection fails (`Product DLL did not acknowledge...`, `Unexpected...`, or mapping errors)
Verify the Minecraft version/loader is supported above, inject on a 64-bit JVM (and after loading into a world for 26.1.2/26.2), restart the game, and inspect `.vapeclient\log\vape421-native-*.log`.

### 5. Verified Render / Loader combinations for modern versions
- **1.21.11 Forge**: Forge `61.0.8`
- **1.21.11 Fabric**: Fabric Loader `0.19.3`
- **26.2 Forge**: Forge `65.1.0`
- **26.2 Fabric**: Fabric Loader `0.19.3`

### 6. Why aren't class names obfuscated in Releases?
Release builds pass `-PnoObfuscation` so crashes and mappings are reproducible and easy to diagnose. Local builds (`.\gradlew.bat build verifyInjectionPayload prepareInjectionBundle` without `-PnoObfuscation`) randomize owned `gg.vape.*` class names on every build and write the map to `build\rename-mapping.txt`.

---

## Embedded Service Configuration

`VapeService` listens on `127.0.0.1:8080` (HTTP) and `127.0.0.1:8091` (Zeus TCP) by default and can be configured with environment variables:

| Variable | Default | Description |
| --- | --- | --- |
| `VAPE_BIND_ADDRESS` | `127.0.0.1` | Bind address (`0.0.0.0` allows LAN connections) |
| `VAPE_HTTP_PORT` | `8080` | HTTP API port |
| `VAPE_ZEUS_PORT` | `8091` | Zeus TCP port |
| `VAPE_DATA_FILE` | `<exe>\.vapeclient\vape-service.json` | Service JSON persistence path |
| `VAPE_ONLINE_BASE_URL` | `http://127.0.0.1:8080` | Client override for HTTP endpoint |
| `VAPE_ZEUS_ADDRESS` | `127.0.0.1:8091` | Client override for Zeus TCP endpoint |

---

## Building from Source

### Requirements

- **Java layer**: JDK 17 (Gradle toolchain; pass `-PtargetRelease=8` for Java 8 bytecode), bundled Gradle Wrapper (`8.8`), and Maven Central / Gradle Plugin Portal access.
- **Native bundle**: Windows x64, Visual Studio 2022 C++ x64 toolchain + Windows SDK, CMake `3.21+`, and a JDK with JNI/JVMTI headers (JDK 8 recommended for 1.7.10 / 1.8.9 / 1.12.2).

### Build & Test Commands

```powershell
# Build & verify Java injection payload
.\gradlew.bat clean build verifyInjectionPayload

# Build complete Windows x64 single-file bundle into build\injection\
.\gradlew.bat prepareInjectionBundle -PtargetRelease=8 `
  -PnativeJavaHome="C:\Program Files\Java\jdk1.8.0_301"

# Run native unit tests
ctest --test-dir build/native -C Release --output-on-failure
```

| Task | Purpose |
| --- | --- |
| `.\gradlew.bat check` | Compile, source coverage, and recovery quality checks |
| `.\gradlew.bat injectionJar` | Build the self-contained Java injection JAR |
| `.\gradlew.bat verifyInjectionPayload` | Verify dependencies and Java 8 bytecode compatibility |
| `.\gradlew.bat buildNative` | Compile x64 `Vape-v4.21Native.dll` and GUI injector `.exe` |
| `.\gradlew.bat prepareInjectionBundle` | Package `build\injection\` bundle |

For native bridge implementation details, see [`native/README_EN.md`](native/README_EN.md).

---

## Credits & License

- **[RSSeeker/Vape-v4](https://github.com/RSSeeker/Vape-v4)** — Upstream recovery maintenance and modern Minecraft support.
- **`OpenVapeCN/OpenVape`** — Original recovered source base and Lunar 1.8.9 reference fixes.
- **Vinject** ([Bilibili](https://space.bilibili.com/3747587773433948)) — Frameless loader UI design.
- Licensed under [CC0 1.0 Universal](LICENSE) (covering contributor-authored code; third-party libraries, fonts, textures, and trademarks remain under their respective licenses).
- Full upstream changelog: [CHANGELOG.md](CHANGELOG.md).
