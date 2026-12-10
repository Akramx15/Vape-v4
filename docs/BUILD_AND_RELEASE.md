# Build Architecture & Release Runbook

This document covers the end-to-end build pipeline (Java + Windows x64 Native), verification gates, obfuscation modes, cloud GitHub Actions workflows, and dual-repository release mirroring.

---

## 1. Build Architecture DAG

```mermaid
flowchart TD
    SRC["Java Sources (src/main/java) + Resources"] --> COMPILE["compileJava (JDK 17 toolchain, targetRelease=8)"]
    SRC --> VER_SRC["verifyRecoveredSources (gg/ + func/, zero raw javassist/org)"]
    SRC --> VER_QUAL["verifyRecoveredSourceQuality (Zero fatal CFR markers)"]
    RES["noto.ttf + chinese.properties.txt"] --> FONT["compileFontCoverageCheck -> verifyFontCoverage"]
    COMPILE --> SHAD["injectionJar (ShadowJar: shade javassist, asm, rhino)"]
    SHAD --> VER_PAY["verifyInjectionPayload (Major <= 52, 8 prefixes, 24 class checks)"]
    VER_PAY --> OBF{"-PnoObfuscation passed?"}
    OBF -->|"No (Default Local)"| OBF_TASK["obfuscatePayload (Random 16-char pkg + build/rename-mapping.txt)"]
    OBF -->|"Yes (CI / Release)"| RAW_JAR["Use build/libs/*-injection.jar directly"]
    OBF_TASK --> CFG["configureNative (CMake x64 + VAPE421_JAVA_HOME + VAPE421_PRODUCT_JAR)"]
    RAW_JAR --> CFG
    CFG --> BNAT["buildNative (MSVC x64 -> Vape-v4.21Native.dll -> embed_dll.cmake -> Vape-v4.21.*.exe)"]
    BNAT --> SIGN["signNativeBundle (scripts/sign-native.ps1: Sign if CN=OpenVape cert exists)"]
    SIGN --> BUNDLE["prepareInjectionBundle -> build/injection/"]
    BNAT --> CTEST["ctest --test-dir build/native -C Release (5 native unit tests)"]
```

---

## 2. Toolchain & Environment Matrix

| Component | Requirement | Pin / Config Location |
| :--- | :--- | :--- |
| **Gradle** | Exact version `8.8` | [`settings.gradle`](../settings.gradle) + `gradlew.bat` |
| **Java Toolchain** | JDK `17` (for building) | [`build.gradle`](../build.gradle) |
| **Java Target Bytecode** | Java `8` (classfile major `<= 52`) | `targetRelease=8` in [`gradle.properties`](../gradle.properties) |
| **Native JNI/JVMTI Headers** | JDK `8` headers via `-PnativeJavaHome=<path>` | [`native/CMakeLists.txt`](../native/CMakeLists.txt) |
| **OS & Compiler** | Windows x64, MSVC (VS 2022+), Windows SDK | [`build.gradle`](../build.gradle) (`resolveVsGenerator`) |
| **CMake** | `3.21+` | [`native/CMakeLists.txt`](../native/CMakeLists.txt) |
| **Repositories** | `mavenCentral()` and `gradlePluginPortal()` | [`settings.gradle`](../settings.gradle) (`FAIL_ON_PROJECT_REPOS`) |

---

## 3. Verification Gates & Packaging Details

### Java Quality & Payload Verification (`gradlew.bat check verifyInjectionPayload`)
- **`verifyRecoveredSources`**: Verifies recovered `gg/**/*.java` and `func/**/*.java` tree coverage and rejects forbidden raw third-party source trees (`src/main/java/javassist`, `src/main/java/org`).
- **`verifyRecoveredSourceQuality`**: Scans every Java file for 4 fatal decompilation markers (`Decompilation failed`, `Unable to fully structure code`, `loose catch block`, `cfr_ignored`).
- **`verifyFontCoverage`**: Compiles [`tools/FontCoverageCheck.java`](../tools/FontCoverageCheck.java) and verifies `src/main/resources/resources/noto.ttf` covers every glyph in `chinese.properties.txt`. If new Chinese glyphs are introduced, rebuild the subset font using [`tools/rebuild_noto.py`](../tools/rebuild_noto.py).
- **`injectionJar`**: Packages a self-contained ShadowJAR and relocates bytecode/script libraries so they never collide with Forge/Fabric `LaunchClassLoader` or `KnotClassLoader` versions:
  - `javassist` -> `gg.vape.shaded.javassist`
  - `org.objectweb.asm` -> `gg.vape.shaded.org.objectweb.asm`
  - `org.mozilla` -> `gg.vape.shaded.org.mozilla`
- **`verifyInjectionPayload`**:
  - Validates 8 required runtime package prefixes (`gg/vape/shaded/javassist/`, `gg/vape/shaded/org/objectweb/asm/`, `com/google/gson/`, `com/google/common/`, `io/netty/`, `org/apache/commons/io/`, `org/lwjgl/`, `gg/vape/shaded/org/mozilla/`).
  - Validates all 24 listed critical classes exist (`NativeBridge`, `ForgePayloadClassLoader`, `EventRenderWorldPassExecutorDrain`, and all version mapping classes).
  - Inspects every `.class` header inside the JAR and fails if any classfile major version exceeds `52` (Java 8).

### Build-Time Class Obfuscation (`obfuscatePayload` vs `-PnoObfuscation`)
- **Default local behavior (obfuscated):** Renames non-shaded `gg/vape/*` classes into a fresh randomized 16-character package and random 16-character class names (preserving method/field names so Minecraft reflection stays valid) and writes `build/rename-mapping.txt`.
- **Whitelisted unrenamed classes (pinned by native JNI/ASM):**
  - `gg/vape/runtime/NativeBridge`
  - `gg/vape/runtime/ForgePayloadClassLoader`
  - `gg/vape/event/impl/EventRenderWorldPassExecutorDrain`
- **CI / Release behavior (`-PnoObfuscation`):** Passes `-PnoObfuscation` so crash logs and JVMTI diagnostics show readable original class names.

### Native Build, Resource Embedding & CTest (`prepareInjectionBundle` + `ctest`)
- **`Vape421Native` (`Vape-v4.21Native.dll`)**:
  - Compiles `dllmain.c`, `loader_bootstrap.c`, `native_bridge.c`, `reflective_loader.c` (`/GS-`), and `generated/payload.rc` (embeds `RCDATA 421` injection JAR).
- **`Vape421LoaderGui` (`Vape-v<VERSION>.exe`)**:
  - Compiles `native/loader_gui/*.cpp`, `native/injector.c`, manifests/icons, and `generated/loader_gui_dll.rc` generated by [`native/embed_dll.cmake`](../native/embed_dll.cmake) (embeds `Vape-v4.21Native.dll` as `RCDATA 422`).
- **`signNativeBundle` ([`scripts/sign-native.ps1`](../scripts/sign-native.ps1))**:
  - Looks up `CN=OpenVape` in `Cert:\CurrentUser\My`. If present: signs `Vape-v4.21Native.dll` -> re-links `Vape421LoaderGui` so `RCDATA 422` holds signed bytes -> signs `Vape-v<VERSION>.exe`. If absent (e.g., on GitHub Actions): logs skip cleanly with exit `0`.
- **`ctest --test-dir build/native -C Release --output-on-failure`** runs 5 unit tests:
  1. `Vape421BootstrapStandalone`
  2. `Vape421BootstrapHandoff`
  3. `Vape421BootstrapRejectsInvalid`
  4. `Vape421BootstrapHandedHandle`
  5. `Vape421LoaderStrings` (validates English fallback across missing/malformed/Spanish/Portuguese/French/unknown configs, and Chinese selection when `"Chinese"` is saved).

---

## 4. Cloud Build & Release Runbook (Recommended)

You do **not** need MSVC or CMake installed locally to produce releases. Use GitHub Actions on the `public` repo (`Akramx15/Vape-v4`) and mirror artifacts to `origin` (`Akramx15/Vape-v4-lunar`).

### Workflows Overview
- **[`.github/workflows/ci.yml`](../.github/workflows/ci.yml)**: Runs automatically on `push` to `main` and `lunar-fix`, PRs, and `workflow_dispatch`. Builds Java + Windows x64 bundle (`-PnoObfuscation`), runs `ctest`, and uploads artifacts (`java-injection-payload`, `windows-x64-injection-bundle`).
- **[`.github/workflows/release.yml`](../.github/workflows/release.yml)**: Runs on manual `workflow_dispatch` (`inputs: tag, overwrite`). Checks out the specified `tag`, runs full Gradle verification + Windows x64 bundle build + `ctest`, checks for existing release assets, and publishes `Vape-v4.21*.exe` + `Vape-v4.21Native.dll` via `softprops/action-gh-release@v2`.

### Step-by-Step Release Procedure
1. **Update version & docs (if releasing a new patch level):**
   - Bump `version = '4.21.XX'` in [`build.gradle`](../build.gradle) and update [`README.md`](../README.md) filenames if the version changed.
2. **Sync branches and push tag BEFORE dispatching `release.yml`:**
   ```powershell
   git checkout main
   git merge --ff-only lunar-fix
   git checkout lunar-fix
   git tag -a v4.21.64-lunar main -m "Vape v4.21.64 Lunar & English build"

   git push public main lunar-fix
   git push origin main lunar-fix
   git push public v4.21.64-lunar
   git push origin v4.21.64-lunar
   ```
3. **Dispatch & monitor `release.yml` on `Akramx15/Vape-v4`:**
   ```powershell
   gh workflow run release.yml -R Akramx15/Vape-v4 --ref main -f tag=v4.21.64-lunar
   gh run list -R Akramx15/Vape-v4 --workflow release.yml -L 3
   gh run watch <RUN_ID> -R Akramx15/Vape-v4 --exit-status
   ```
4. **Verify public release assets:**
   ```powershell
   gh release view v4.21.64-lunar -R Akramx15/Vape-v4 --json tagName,name,isPrerelease,assets,url
   ```
5. **Mirror release assets to private backup repo `Akramx15/Vape-v4-lunar`:**
   ```powershell
   $tmp = New-Item -ItemType Directory -Force -Path "$env:TEMP\vape-release-mirror"
   gh release download v4.21.64-lunar -R Akramx15/Vape-v4 -D $tmp.FullName
   gh release create v4.21.64-lunar "$($tmp.FullName)\*" -R Akramx15/Vape-v4-lunar --title "Vape v4.21.64-lunar" --notes "Mirrored from Akramx15/Vape-v4 release v4.21.64-lunar."
   Remove-Item -Recurse -Force $tmp.FullName
   ```

> **Artifact Storage Note:** Running `ci.yml` repeatedly on the private repo (`Akramx15/Vape-v4-lunar`) consumes GitHub Free's `500 MB` private artifact quota (which caused run `46431919095` on `2026-11-30` to fail at `upload-artifact`). Prefer running builds on `public` (`Akramx15/Vape-v4`) and mirroring final Releases to `origin`.

---

## 5. Local Build & Test Playbook

Run from repository root in PowerShell (`x64` Windows):

```powershell
# Fast Java-only compilation, quality checks, and Java 8 bytecode validation
.\gradlew.bat clean check verifyInjectionPayload --stacktrace

# Full Windows x64 bundle (readable diagnostics, matches CI/Release output)
.\gradlew.bat prepareInjectionBundle -PnoObfuscation -PtargetRelease=8 `
  -PnativeJavaHome="C:\Program Files\Java\jdk1.8.0_301" --stacktrace

# Full Windows x64 bundle (randomized obfuscated class names -> build/rename-mapping.txt)
.\gradlew.bat prepareInjectionBundle -PtargetRelease=8 `
  -PnativeJavaHome="C:\Program Files\Java\jdk1.8.0_301" --stacktrace

# Native unit test suite
ctest --test-dir build/native -C Release --output-on-failure
```

Output directory: `build/injection/` (`Vape-v4.21.*.exe`, `Vape-v4.21Native.dll`, `README.md`, `README_EN.md`).

---

## 6. Dual-Remote Sync & Disaster Recovery Verification

```powershell
# Confirm all 3 remotes are configured cleanly
git remote -v

# Verify branch parity across local, public, and private backup
git rev-parse main lunar-fix
git ls-remote --heads origin
git ls-remote --heads public
```

- Because `upstream` (`RSSeeker/Vape-v4`) currently returns `HTTP 451`, **never rewrite or prune `origin` (`Akramx15/Vape-v4-lunar`)** unless immediately replacing it from a verified local clone.
