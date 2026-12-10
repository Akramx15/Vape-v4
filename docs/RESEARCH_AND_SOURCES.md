# Research Knowledge Base, Sources & Fork Discovery Playbook

This document catalogs every investigated repository, upstream fork, companion client architecture, and search methodology used to build and maintain this project. **Future AI agents and engineers asked to search GitHub/Codeberg for upstream updates or new compatibility fixes must consult Sections 2 and 3 first.**

---

## 1. Ecosystem Lineage & Fork Intelligence Matrix

| Repository / Source | Host & Status | Core Heritage & Notable Contributions | Disposition in This Repo |
| :--- | :--- | :--- | :--- |
| **`RSSeeker/Vape-v4`** | GitHub (**`HTTP 451`** as of `2026-12-10`) | Active recovery base through `v4.21.63` (`a4d592e`): GUI loader, manual-map reflective injector, embedded `VapeService`, Rhino `1.7.15` scripts, `1.21.11` / `26.1.2` / `26.2` Fabric & Forge, `WalksyLib`, `AimAssist Always run`, `BedPlates`/`BedBreaker`/`PotionEffectIconTexture` fixes. | **Adopted base** up to `a4d592e` (`main` ancestor). |
| **`OpenVapeCN/OpenVape`** | GitHub (**`HTTP 451`**) | Original public source recovery & hotfixes: `fcbf9dc` (Lunar 1.8.9), `4caa426` (`ItemESP` fix), `1ab54ad` (`26.2` `ThreadBoundCallbackMappingTask`). | **Adopted patches** via `fb25276`. |
| **`TunxxVN/VapeV4.21`** & **`Nhan-209/VapeV4.21`** | GitHub | Preserved `OpenVapeCN` commit `fcbf9dc` containing `class_data_matches_target` (`native_bridge.c`), `BytecodeClassPool.ensureRuntimeClassPath`, and `lunar_dump.c`. | **Ported clean core fix** (`native_bridge.c` + `BytecodeClassPool.java`) in `fb25276`; omitted diagnostic `lunar_dump.c`. |
| **`ldk252014/OPENVape-v4`** | GitHub | `RSSeeker`-based fork with **TellyBridge 1.8.9** landing & rotation stability patches. | **Ported** cleanly in `6023310` (`Scaffold.java`, `ScaffoldPointRotationController.java`, `TellyBridgeScaffoldMode.java`, `PlayerMovementTask.java`). |
| **`arsnexc/Vape-v421`** | GitHub | English UI/loader defaults, `ProfileDataRetention`, `ConfigJsonUtils` case-insensitive matching, `FileStore` persistence hardening (`SoulboundV1` release). | **Ported & clean-room hardened** in `6d3f621` & `7f558e9` (stripped all `Inevitable`/`Soulbound` branding). |
| **`0n4u/vape-v4.21-unlocker`** | GitHub | Offline Lunar Client Cosmetics / Badges / Emotes unlocker (~3,700 LOC C++/Java). | **Deferred (ADR-007)** — documented candidate for an optional future branch. |
| **`n45/vape-v4`** | **Codeberg** | Non-GitHub backup mirror with Lunar 1.8.9 (`7962ce3`), `OpenVapeCN` hotfix (`f3046e8`), and offline profile history (`b61f125`). | **Monitored** as resilient post-DMCA reference mirror. |
| **`RickyidRickyid/VapeV4.21`** & **`VapeV4.21-Telly`** | GitHub | Community preservation archive + dedicated Telly scaffold port. | **Cross-referenced** during TellyBridge & mapping audits. |
| **`Padawan986/Vape-V4`** | GitHub | Config-store fallback locations (`114ca4c`) & `PartyActivityListPanel` NPE guard (`a42b1a2`). | **Cross-referenced** during persistence audit (`7f558e9` covers fallback/retention independently). |
| **`xiaozhou233/OrangeX-Client`** | GitHub | Renamed multiversion injected fork (`1.8.9` Lunar/Badlion + `Fabric262Mappings`), named config saving, module/wrapper docs. | **Cataloged** via code-symbol search as an external multiversion fork reference. |
| **`Skid-Technology/chat-v4`**, **`minecrafttzh/OpenVape4.21`**, **`xiaoyu777-coder/VapeV4.21`** | GitHub | Community mirrors / renamed forks sharing `PrimaryMappingTaskSet` and modern Fabric mappings. | **Cataloged** as lineage verification points. |
| **`Polyfrost/OneLauncher`**, **`Polyfrost/OneClient`**, **`Polyfrost/OneConfig`** | GitHub | Open-source launcher, branding modpack (`MixinGameRenderer`, `MixinGui`, `MixinTitleScreen`), and config UI (`Right Shift` default keybind). | **Analyzed** for `OneClient` window detection (`6d3f621`) and `Ornithe 1.8.9` feasibility (Section 4). |
| **`cev-api/Vapor`** | GitHub | Pure Fabric-mod Mixin rewrite attempt (`1.21.11` / `26.2`). | **Evaluated & rejected as base** — lacks native/injection architecture and misses several gameplay hooks. |

---

## 2. Fork & Source Discovery Methodology (Playbook for Future Searches)

Because many OpenVape-derived repositories avoid `"Vape"` in their repository name (e.g., `OrangeX-Client`, `chat-v4`) or move to alternative hosts after GitHub DMCA/`HTTP 451` blocks, **never rely solely on repository-name searches**. Use this three-stage workflow:

### Stage A — Code-Symbol Fingerprinting on GitHub
Run `gh api` `/search/code` queries against unique internal symbols of this codebase:

| Search Query | What It Finds |
| :--- | :--- |
| `"PrimaryMappingTaskSet"` | Nearly every full Java recovery derivative, regardless of repo name. |
| `"Vape421BootstrapV2"` | Forks preserving the v2 Win32 loader bootstrap architecture. |
| `"class_data_matches_target"` | Forks containing the `OpenVapeCN` Lunar 1.8.9 OptiFine/Genesis fix (`fcbf9dc`). |
| `"Vanilla189Mappings"` / `"Badlion189Mappings"` | Forks covering legacy `1.8.9` client targets. |
| `"Fabric12111Mappings"` / `"Fabric262Mappings"` | Forks updated for modern `1.21.11` and `26.2` Fabric runtimes. |
| `"gg.vape" <feature>` | Feature-specific ports (e.g., `"gg.vape" ornithe`, `"gg.vape" oneclient`, `"gg.vape" telly`). |

Example PowerShell discovery snippet:
```powershell
$q = [uri]::EscapeDataString('"class_data_matches_target"')
(gh api "search/code?q=$q&per_page=30" | ConvertFrom-Json).items |
  ForEach-Object { "$($_.repository.full_name) -> $($_.path)" } | Sort-Object -Unique
```

### Stage B — Non-GitHub Mirror Discovery (Codeberg & Gitee)
When GitHub repositories return `HTTP 451`:
1. Query Codeberg's REST v1 API:
   - `https://codeberg.org/api/v1/repos/search?q=vape&limit=20`
   - `https://codeberg.org/api/v1/repos/search?q=openvape&limit=20`
2. Check known intact mirrors such as `https://codeberg.org/api/v1/repos/n45/vape-v4/commits`.

### Stage C — 10-Second Fork Triage Protocol
Once a candidate repository is found, inspect four files before cloning:
1. `src/main/resources/mappings/` directory listing -> reveals exact supported MC/loader matrix.
2. `native/native_bridge.c` -> check presence of `class_data_matches_target` (Lunar 1.8.9 fix) and `detect_badlion_189_runtime`.
3. `build.gradle` (`version =`) and top entries of `CHANGELOG.md` -> reveals how recent the base recovery is relative to our `4.21.63`.
4. `native/loader_gui/controller_model.cpp` & `loader_strings.cpp` -> reveals loader discovery rules, auto-inject defaults, and UI localization.

---

## 3. Safe Surgical Porting Methodology

Follow this checklist whenever backporting fixes from an external fork:

1. **Isolate the minimal semantic diff:** Read only the commit/file implementing the fix; exclude debug helper binaries or unrelated scaffolding (for example, omitting `native/lunar_dump.c` when porting `fcbf9dc`).
2. **Audit against [`AGENTS.md`](../AGENTS.md) invariants:** Verify the patch does not violate `targetRelease=8`, the 3-class obfuscation whitelist, `/GS-`, the `424`-byte `Vape421BootstrapV2` layout, or `loader_strings_test.cpp`.
3. **Scrub third-party branding:** Never introduce strings, identifiers, or telemetry URLs belonging to third-party repacks (e.g., `Inevitable`, `Soulbound`).
4. **Rebase linearly on a branch, never merge blindly:** Commit small, scoped patches onto `lunar-fix` so `git diff main..lunar-fix` remains cleanly reviewable.
5. **Verify deterministically via CI + CTest:** Push to a branch covered by `.github/workflows/ci.yml`, confirm `verifyInjectionPayload` + `prepareInjectionBundle` + `5/5` `ctest` tests pass, and test the resulting `.exe` against `.vapeclient\log\`.

---

## 4. Deep Research Brief: OneClient & Ornithe 1.8.9 Architecture

Verified from `Polyfrost/OneLauncher`, `Polyfrost/OneClient`, and `Polyfrost/OneConfig`:

### Why OneClient Behaves Differently Across Versions

| OneClient Setup | Underlying Loader & Rendering | Current Status with This Repo |
| :--- | :--- | :--- |
| **OneClient `1.21.11` / `26.1.2` / `26.2` (Fabric)** | Standard **Fabric (`KnotClassLoader`)** + LWJGL 3 (`GLFW`) + `OneConfig` (`Right Shift`) + **OpenGL** *(switch off Vulkan on `26.2`)*. | **Supported** — detected automatically by `containsGameWindowKeyword` (`OneClient`), and `INSERT` avoids `OneConfig`'s `Right Shift` conflict. |
| **OneLauncher `Forge 1.8.9` Cluster** | Standard **Forge `1.8.9`** (`LaunchClassLoader`, SRG mappings, LWJGL 2). | **Supported** via `forge189` mappings. |
| **OneClient `1.8.9` Default (Ornithe)** | **Ornithe (`GameLoader::Ornithe`)** running Fabric Loader with **Calamus intermediary (`net.minecraft.unmapped.C_...`) + Feather mappings** (`feather-overrides.tiny`), `PolyCompose` UI, and optional LWJGL 3 packs. | **Not yet implemented (`Phase 3`)** — loader discovers window/process, but `1.8.9` mapping routing in `NativeBridge.java` falls back to `Vanilla189Mappings` / `forge189`, causing class/method lookups to miss `C_...` targets. |

### Four-Part Technical Blueprint for Native `Ornithe 1.8.9` Support (Future Phase 3)
1. **Detection (`NativeBridge.java`):** Differentiate `FabricLoader` + `1.8.9` (`Ornithe`/`Calamus` classes present) from `Vanilla 1.8.9` and `Forge 1.8.9` instead of routing all `versionId == 15` runtimes solely through `Vanilla189Mappings` or Forge SRG.
2. **Intermediary Mappings (`Ornithe189Mappings`):** Add a Calamus (`C_...`) / Feather `1.8.9` mapping provider parallel to `Fabric12111Mappings` / `Fabric262Mappings`.
3. **Dynamic LWJGL 2 / LWJGL 3 Display Probing (`1.8.9`):** Probe `org.lwjgl.glfw.GLFW` dynamically at runtime rather than assuming `1.8.9` always uses LWJGL 2 `org.lwjgl.opengl.Display` / `WindowsDisplay`.
4. **`OneConfig` Focus & Overlay Guard:** Yield ClickGUI mouse/keyboard capture cleanly whenever `OneConfig` GUI screens are active (mirroring the `WalksyLib` compatibility layer), and render HUD overlays cleanly after `Polyfrost/OneClient` `MixinGameRenderer` / `MixinGui` passes.

---

## 5. In-Repo Reverse-Engineering Archive (`docs/reverse/`)

The repository preserves earlier deep reverse-engineering and competitive analysis notes under [`docs/reverse/`](reverse/):

| Document | Focus |
| :--- | :--- |
| [`Vape官方启动器-逆向对比.md`](reverse/Vape%E5%AE%98%E6%96%B9%E5%90%AF%E5%8A%A8%E5%99%A8-%E9%80%86%E5%90%91%E5%AF%B9%E6%AF%94.md) | Official Vape loader protocol & startup comparison. |
| [`Kiss与Zen-反反作弊与注入绕过.md`](reverse/Kiss%E4%B8%8EZen-%E5%8F%8D%E5%8F%8D%E4%BD%9C%E5%BC%8A%E4%B8%8E%E6%B3%A8%E5%85%A5%E7%BB%95%E8%BF%87.md) | Anti-anticheat & injection comparison across Kiss/Zen clients. |
| [`对比-KissClient-ESP-vs-Vape.md`](reverse/%E5%AF%B9%E6%AF%94-KissClient-ESP-vs-Vape.md) | Rendering/ESP design comparison. |
| [`对比-KissClient-自瞄-vs-Vape.md`](reverse/%E5%AF%B9%E6%AF%94-KissClient-%E8%87%AA%E7%9E%84-vs-Vape.md) | Combat/AimAssist design comparison. |
| `KissFabric-1.7.3-*.md` & `docs/reverse/specs/kiss-*.md` | KissFabric module inventories, string tables, AI/crystal/rotation specs. |
