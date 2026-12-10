# HANDOFF.md — Engineering Continuity, Decisions, Risks & Roadmap

> **Audience:** Principal Engineers, maintainers, and AI coding agents picking up this repository without prior session history.  
> **Baseline:** `v4.21.63-lunar` (`d383cb2`, rebased on `RSSeeker/Vape-v4` `v4.21.63` / `a4d592e`)  
> **Last Audited:** `2026-12-10`

---

## 1. Executive Status Snapshot

This repository is a production-hardened Windows x64 fork of the Vape 4.21 Java + JNI/JVMTI recovery project, customized to support **Lunar Client 1.8.9 (OptiFine/Genesis)**, **English-first UX**, **`INSERT` ClickGUI binding**, **`OneClient` window discovery**, **TellyBridge 1.8.9 stability**, and **resilient config/service persistence**.

### Repository & Release Topology

```mermaid
flowchart LR
    UP["RSSeeker/Vape-v4 (HTTP 451 Blocked)"] -. "Historical Base (v4.21.63 / a4d592e)" .-> LOC["Local Repo (Vape-v4: main + lunar-fix)"]
    LOC -->|"origin (canonical backup, PRIVATE)"| PRIV["Akramx15/Vape-v4-lunar"]
    LOC -->|"public (showcase + free CI, PUBLIC)"| PUB["Akramx15/Vape-v4"]
    PUB -->|"workflow_dispatch: release.yml (windows-latest)"| PREL["Public Release v4.21.63-lunar"]
    PREL -->|"gh release download + gh release create"| PRIVREL["Private Release v4.21.63-lunar"]
```

### Verified Commit Stack (Above `v4.21.63` / `a4d592e`)

| Commit | Scope | Summary |
| :--- | :--- | :--- |
| `fb25276` | `native/native_bridge.c`, `BytecodeClassPool.java`, `ItemESPGroup.java`, `PrimaryMappingTaskSet.java` | Ported Lunar 1.8.9 `class_data_matches_target` identity guard, `BytecodeClassPool.ensureRuntimeClassPath`, ItemESP fix, and 26.2 `ThreadBoundCallbackMappingTask`. |
| `6d3f621` | `ClientSettings*.java`, `PublicProfileSettings.java`, `controller_model.cpp`, `loader_strings.cpp`, `loader_strings_test.cpp` | Switched default UI & loader language to English, changed default ClickGUI keybind to `INSERT`, and expanded window detection to `Minecraft` / `Lunar` / `Feather` / `OneClient`. |
| `6023310` | `Scaffold.java`, `ScaffoldPointRotationController.java`, `TellyBridgeScaffoldMode.java`, `PlayerMovementTask.java` | Ported TellyBridge 1.8.9 landing and rotation stability fixes. |
| `7f558e9` | `ProfileDataRetention.java` + 17 config/sync/service Java classes | Added cross-version unknown module/value retention, case-insensitive `ConfigJsonUtils` lookup, and hardened `.vapeclient\` / `FileStore` / `VapeService` persistence. |
| `911d4b3` | `.github/workflows/ci.yml` | Triggered CI on `lunar-fix` and added `-PnoObfuscation` for readable diagnostics artifacts. |
| `d383cb2` | `README.md`, `README_ZH.md`, `.github/workflows/release.yml` | Replaced root `README.md` with English documentation, archived Chinese in `README_ZH.md`, and localized `release.yml`. |

### Shipped Release Artifacts (`v4.21.63-lunar`)

| Artifact | Size (Bytes) | Role |
| :--- | :--- | :--- |
| `Vape-v4.21.63.exe` | `40,865,280` | Single-file Windows x64 GUI loader (embeds `Vape-v4.21Native.dll` as RCDATA `422` and injection JAR as RCDATA `421`). |
| `Vape-v4.21Native.dll` | `40,447,488` | Optional external native DLL (if placed beside the `.exe`, overrides embedded resource `422`). |

Both `Akramx15/Vape-v4` (`PUBLIC`) and `Akramx15/Vape-v4-lunar` (`PRIVATE`) hold identical commits on `main`/`lunar-fix` and identical release assets under tag `v4.21.63-lunar`.

---

## 2. Architecture Decision Records (ADRs)

### ADR-001: Single-Base Linear Rebase Strategy vs Multi-Fork Sprawl
- **Decision:** Keep a single clean base (`RSSeeker/Vape-v4` up to `v4.21.63`) on `main` and maintain our customizations as clean, atomic commits on `lunar-fix` (fast-forwarded to `main` on release).
- **Rationale:** Merging divergent community forks creates massive conflict surface area across 1,000+ Java files. Keeping our delta compact (~6 commits) makes upgrades or audits deterministic.

### ADR-002: Cloud-First Windows x64 Builds via GitHub Actions (`windows-latest`)
- **Decision:** Use `.github/workflows/ci.yml` and `.github/workflows/release.yml` on `windows-latest` runners for official builds and tests (`gradlew.bat` + `ctest`).
- **Rationale:** Building native targets requires Visual Studio C++ x64 toolchains, Windows SDK, CMake `3.21+`, JDK 17, and JDK 8 JNI/JVMTI headers simultaneously. Cloud CI ensures reproducible builds without polluting local workstations.

### ADR-003: GitHub Releases + Asset Mirroring Over Git-Committed Binaries or Private Artifacts
- **Decision:** Build and publish binaries via `release.yml` on `Akramx15/Vape-v4`, then mirror assets to `Akramx15/Vape-v4-lunar` via `gh release download` + `gh release create`.
- **Rationale:**
  1. Keeps ~80 MB of compiled `.exe`/`.dll` binaries out of git history.
  2. Avoids hitting the **GitHub Free private-repo Actions artifact storage quota** (`500 MB`), which caused `upload-artifact@v4` to fail in private CI run `46431919095` on `2026-11-30`.

### ADR-004: English-First UX & `INSERT` Default ClickGUI Keybind
- **Decision:** Default both ClickGUI and GUI loader strings to English (keeping Chinese selectable) and bind ClickGUI to **`INSERT`** instead of `Right Shift`.
- **Rationale:** On **Lunar Client** and **Polyfrost OneConfig**, `Right Shift` is already bound by default to client settings menus, causing immediate input/focus collisions.

### ADR-005: Upstream `v4.21.63` Safe Auto-Inject Default (`false`) with Expanded Window Discovery
- **Decision:** Keep `v4.21.63`'s default `autoInjectEnabled_ = false` (`enabled = 0` in `controller_model.cpp`) while retaining `containsGameWindowKeyword` (`minecraft`, `lunar`, `feather`, `oneclient`).
- **Rationale:** Silent auto-injection when no `auto.preference` file exists surprises users and risks double-injecting or injecting wrong JVMs. Expanding window discovery covers modern launchers cleanly while letting users opt into auto-inject explicitly.

### ADR-006: Unobfuscated Releases (`-PnoObfuscation`) vs Obfuscated Local Builds
- **Decision:** Keep `-PnoObfuscation` in `ci.yml` and `release.yml`, while leaving build-time ASM obfuscation enabled by default for local builds (`build/rename-mapping.txt`).
- **Rationale:** Unobfuscated CI/Release builds yield readable JVMTI/Java stack traces inside `.vapeclient\log\` when diagnosing runtime compatibility across Minecraft versions. Users wanting randomized package/class names can build locally without `-PnoObfuscation`.

### ADR-007: Deferring Lunar Cosmetics Unlocker (`0n4u/vape-v4.21-unlocker`)
- **Decision:** Do not merge `0n4u`'s ~3,700 LOC C++/Java Lunar cosmetics/emotes unlocker into the core branch.
- **Rationale:** Cosmetic unlocking significantly expands maintenance surface and alters Lunar internal hooks unrelated to core client stability. Keep it documented in [`docs/RESEARCH_AND_SOURCES.md`](docs/RESEARCH_AND_SOURCES.md) as an optional future branch.

---

## 3. Active Risk Register & Mitigations

| ID | Severity | Risk | Status / Evidence | Mitigation |
| :--- | :--- | :--- | :--- | :--- |
| **RISK-01** | **CRITICAL** | **Upstream HTTP 451 / Takedown Risk** | Verified `2026-12-10`: `RSSeeker/Vape-v4` and `OpenVapeCN/OpenVape` both return `HTTP 451 (Repository access blocked)` on GitHub. `Akramx15/Vape-v4` belongs to that public fork network. | **Treat `Akramx15/Vape-v4-lunar` (`PRIVATE`, non-fork) and local git clone as canonical backups.** Always mirror commits, tags, and Releases to `origin`. Consider Codeberg mirror if public GitHub access is impacted. |
| **RISK-02** | **MEDIUM** | **Private Repo Actions Quota / Storage Cap** | Observed on `2026-11-30`: `ci.yml` run `46431919095` on `Akramx15/Vape-v4-lunar` failed at `upload-artifact` due to `Artifact storage quota has been hit`. | Run heavy builds on public repo (`public`) when online, or keep retention low (`retention-days: 14`) and clear old Actions artifacts in GitHub Settings -> Billing before building privately. |
| **RISK-03** | **MEDIUM** | **Unsigned CI Binaries Trigger SmartScreen / AV** | `scripts/sign-native.ps1` skips Authenticode signing when `CN=OpenVape` cert is absent on CI runners. | Normal expected behavior; never install untrusted root certs blindly. If local signing is desired later, use a local dev/code-signing certificate via `scripts/sign-native.ps1`. |
| **RISK-04** | **LOW** | **MC 26.2 Vulkan Graphics Backend Crash** | MC `26.2` defaults/supports Vulkan; Vape's OpenGL renderer throws `No context is current`. | Documented in `README.md`: switch Video Settings -> Graphics API to `OpenGL` (`preferredGraphicsBackend: "opengl"` in `options.txt`). |

---

## 4. Diagnostic & Failure-Signature Playbook

Always inspect `.vapeclient\log\vape421-native-<pid>-<timestamp>.log` and `.vapeclient\extension.log` beside `Vape-v4.21.*.exe` first.

| Observed Symptom / Log Signature | Root Cause | Resolution |
| :--- | :--- | :--- |
| Loader says `Finished Loading` cleanly, but ClickGUI never opens; log shows `Task 4: EntityRendererEventMappingTask` failed and `cannot find net.minecraft.entity.Entity: pk found` / `Gui: avp found`. | Running **Lunar Client 1.8.9 (OptiFine/Genesis)** on a build lacking the `fcbf9dc` patch. | Use our build (`>= v4.21.63-lunar`, containing commit `fb25276`: `class_data_matches_target` + `BytecodeClassPool.ensureRuntimeClassPath`). |
| Game or ClickGUI does not appear in launcher list (`Minecraft not found`). | Target window title lacks `Minecraft`/`Lunar`/`Feather`/`OneClient`, or JVM hasn't initialized its main window yet. | Wait until main menu (or in-world on `26.1.2`/`26.2`), ensure 64-bit JVM, or inject directly via CLI: `Vape-v4.21.63.exe -nogui <PID>`. |
| Loader hangs indefinitely after selecting a PID. | Same target JVM already has a mapped DLL (`g_single_instance_mutex`) or was previously injected. | Restart Minecraft completely before injecting again. |
| Crash or `No context is current` on Minecraft `26.2`. | Target instance is running on the **Vulkan** backend. | Switch Video Settings -> Graphics API to **OpenGL** and restart Minecraft. |
| Injects into **OneClient 1.8.9**, mappings fail on `C_...` class names. | OneClient's default 1.8.9 runtime uses **Ornithe** (Calamus `C_...` intermediary + Feather mappings), not Forge/MCP. | Either create a `Forge 1.8.9` cluster in OneLauncher (works out-of-box), use OneClient `1.21.11`/`26.1.2` Fabric, or implement Phase 3 (`Ornithe189Mappings`). |
| Online profile/account call fails (`Connection refused: getsockopt` in logs) or config fails to save on shutdown. | Embedded `VapeService` port conflict (`8080`/`8091`), external env override, or strict config key case mismatch. | Ensure `VAPE_ONLINE_BASE_URL` is unset or points to local `127.0.0.1:8080` (`prepareLocalAccess` only binds loopback); build includes `7f558e9` (`ProfileDataRetention`, `ConfigJsonUtils`, atomic `FileStore`). |

---

## 5. Phased Engineering Roadmap

### Completed (Shipped in `v4.21.63-lunar`)
- **Phase 1 — Core Compatibility & UX:** Lunar 1.8.9 OptiFine/Genesis bytecode identity fix (`fb25276`), ItemESP & MC 26.2 UI fix, English default UI & loader strings (`6d3f621`), `INSERT` ClickGUI bind, `OneClient`/`Lunar`/`Feather`/`Minecraft` window discovery.
- **Phase 2 — Stability & Operations:** TellyBridge 1.8.9 stability (`6023310`), config/profile/service retention & durability (`7f558e9`), upstream `v4.21.62` + `v4.21.63` rebase, English docs + Release workflow (`d383cb2`), dual-repo public + private Release distribution.

### Future / Optional Phases
- **Phase 2-Ext (Optional): Lunar Cosmetics Unlocker**
  - Port offline cosmetics/badges/emotes from `0n4u/vape-v4.21-unlocker` on a dedicated feature branch (never straight to `main` without testing).
- **Phase 3: Native OneClient `1.8.9 Ornithe` Support** *(see full technical blueprint in [`docs/RESEARCH_AND_SOURCES.md`](docs/RESEARCH_AND_SOURCES.md))*
  1. Add `Ornithe189Mappings` (Calamus intermediary `net.minecraft.unmapped.C_...` + Feather mappings) alongside `Vanilla189Mappings` / `Forge` `1.8.9` routing in `NativeBridge.java`.
  2. Probe `org.lwjgl.glfw.GLFW` dynamically in `1.8.9` so Ornithe/LWJGL 3 packs work without assuming LWJGL 2 `Display`.
  3. Add `OneConfig` active-screen focus guard so ClickGUI input yields cleanly when OneConfig overlays are open.
- **Phase 4: Post-451 Resilience & CI Hygiene**
  1. Add `paths-ignore` for pure Markdown/doc commits in `.github/workflows/ci.yml` to save CI minutes on both repos.
  2. Emit `SHA256SUMS.txt` alongside `.exe` and `.dll` in `.github/workflows/release.yml`.
  3. Maintain a periodic backup mirror outside GitHub (e.g., Codeberg private repo) given upstream's `HTTP 451` takedown.
