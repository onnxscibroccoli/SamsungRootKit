# BUILD_NOTES — SamsungRootKit v1.0.0 (GitHub First Public Release)

> This file is release packaging notes and is not required by the build system; it can be safely deleted.

## Package Identity

- versionName **1.0.0** / versionCode **100** (`appVersion` in `app/build.gradle.kts` is the sole version source)
- **GitHub first public release (2026-10-14)**: Version numbering system reset from this point; all future updates increment from 1.0.0 (encoding rule `major*100 + minor*10 + patch`).
- Behavioral baseline = internal 6.2.x finalized form (no behavioral differences, only version number reset).
- ⚠️ **Downgrade note**: `100 < 620` (internal 6.2.0). To install this version over a device previously built from internal 620, first uninstall or use `adb install -r -d`.
- Signing certificate SHA-256 `09d8801cf1457a32e5ad21d49b61f3e183876ef855e73ba4559b37581674baed`
  (DN=CN=Samsung Root Kit, OU=Release, O=Independent, L=Shanghai, C=CN).
  **keystore.properties and srk-release.jks are not included in the package** (signing secrets); template see `keystore.properties.example`.

## Pre-built Binaries (Not Compiled from Source in This Package — Please Be Aware)

| File | Identity | Description |
|---|---|---|
| `assets/dfreroot/df_reroot.apk` | Embedded **DFReroot v2.2.0** (versionCode 40), sha256 `6fd5e485…018bb` | DFReroot integration APK embedded in SRK (KSU path dispatch direct exec fix + dual-path real-device verification passed). Externally named uniformly as **DFReroot v2.2.0**, no longer suffixed with internal build number |
| `assets/dfroot/ksud_next_wrap.sh` | DF chain Next path wrapper v12, sha256 `6e950345…` | Normal working baseline (independently maintained from the wrapper inside the embedded DFReroot) |
| `assets/dfroot/ksud_wrap.sh` | DF chain KSU path wrapper, sha256 `12474035…` | Pre-placed script asset |
| `assets/payload/*` (85 files) | SRK chain payload set (adapted per firmware) | List `assets/payloads.list` (94 targets) + `assets/SHA256SUMS.txt` (98 entries) |
| `assets/tools/ksu_tools/` · `ksu_next_tools/` | KernelSU v3.3.0 / KernelSU-Next v3.4.0 dual-variant materials | Unified multi-KMI ksud + root helper + Manager APK |
| `jni/ko/dirtyfrag-*.ko` (7 files) | DF chain precompiled kernel modules (android12-5.10 ~ android17-6.18) | Closed-source binary assets, not rebuildable; inlined into `libexp.so` by `exp.c` via `.incbin` |
| `lib/arm64-v8a/libexp.so` | Shared SRK/DF exploit engine | **Compiled from in-package `jni/` source**, requires NDK 27.2.12479018 |

## Build Notes

- NDK **27.2.12479018** / compileSdk 37 / minSdk 31 / targetSdk 35; StringFog enabled for release (no plaintext in resulting dex; `com.samsung.rootkit.df.*` bridge package excluded).
- Output filename uniformly generated from `appVersion`: `SamsungRootKit_v1.0.0.apk`.
- Local builds previously used direct GradleMain launch (no cygpath, do not use `./gradlew`); standard environments can use the repository's own wrapper (Gradle 9.4.1).
- Before building, write `local.properties` (`sdk.dir`; excluded by `.gitignore`, not committed).

## First-Release Reset Notes

- Historical internal version records (v2.x – v6.2.x) are archived as-is in `docs/CHANGELOG_HISTORY.md`, for provenance only; they are not part of the current version documentation.
- Packaging list and verification: root `SHA256SUMS.txt` covers all files inside the package (except itself).
