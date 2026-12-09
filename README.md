# Samsung Root Kit — Offline Android App (DF Chain Preferred · SRK Chain Fallback · DFE Persistence)

**Version 1.0.0** (versionCode 100, GitHub first public release 2026-10-14)

Fully offline temporary Root toolkit for Samsung Galaxy.
Built-in dual independent privilege escalation chains — **DF chain preferred, SRK chain automatic fallback**; DF chain is for fast escalation, and only after successful SRK chain does it enter **DFReroot (DFE) persistence configuration**.

> ⚠️ For learning and security research only. May cause KNOX fuse trip and warranty void. Please read the full disclaimer at the end.

---

## Dual-Chain Privilege Escalation Architecture (Core Design)

| Chain | Escalation Method | Positioning | After Success |
|---|---|---|---|
| **DF Chain (Preferred)** | DirtyFrag kernel vulnerability engine | One-click fast escalation, fastest path | Complete (no DFE) |
| **SRK Chain (Fallback)** | CVE-2026-43499 + Shizuku (ADB-level shell, UID 2000) | Auto-takes over when DF fails / inapplicable | Guide into DFE persistence configuration |

**Standard Flow**:

```
① DF chain preferred fast escalation (DirtyFrag)
   │
   ├─ Success ──▶ Complete (fast escalation, no DFReroot / persistence)
   │
   └─ Failure or firmware not applicable
        │  3 consecutive failures ⇒ 3-strike auto-disables DF chain (prevents infinite reboot loop, can be manually re-enabled)
        ▼
② Auto-fallback to SRK chain (CVE-2026-43499)
   │  · payload adapted per firmware: built-in 21 board names / 94 firmware configs / 85 payloads
   │  · Firmware not in list can import payload + root helper via SAF
   │
   └─ Success ──▶ ③ Guide into DFReroot (DFE) persistence configuration
```

Both chains provide **KernelSU / KernelSU-Next** manager variants. After selection, subsequent runs use the same variant and do not mix versions:

| Variant | Kernel Module Name | Manager Package Name |
|---|---|---|
| 🔴 **KernelSU** | `kernelsu` | `me.weishu.kernelsu` |
| 🔵 **KernelSU-Next** | `kernelsu_next` | `com.rifsxd.ksunext` |

---

## Features

- **Fully offline**: payload, ksud, root helper, Manager APK all packaged inside the App; no network required at runtime
- **Dual-chain coordination**: DF chain (DirtyFrag) preferred for fast escalation, auto-fallback to SRK chain (CVE-2026-43499) on failure; successful SRK chain guides into DFReroot (DFE) persistence configuration
- **Shizuku permission integration**: SRK chain obtains shell (UID=2000) via Shizuku, equivalent to `adb shell`, no PC required
- **Full replication of run_root.sh flow**: push files → warmup → trigger exploit → verify root → late-load KernelSU → install Manager
- **Automatic device matching**: reads `ro.build.fingerprint` to auto-match corresponding payload; KMI auto-detection selects root helper
- **Firmware-level payload adaptation**: SRK chain payloads adapted per firmware (94 configs / 85 payloads); custom firmware supports SAF import
- **Asset integrity verification**: before push, verifies SHA-256 of each file against built-in `SHA256SUMS.txt`; damaged or replaced binaries are refused
- **3-strike failure protection**: 3 consecutive DF chain failures auto-disable the master switch and fall back to SRK chain, preventing infinite reboot loops; one success resets the counter; auto-unlock after OTA
- **Escalation timing statistics**: result page shows total time from “400 kernel warmups finished → root escalation succeeded”

---

## Supported Devices

Total **21 board names / 94 firmware configurations**, of which **85** have independent payloads (the remaining 9 reuse source payloads via `aliasOf`).

| Series | Board Name | Model | Model Number | Firmware Entries | KMI |
|---|---|---|---|---|---|
| **S23** | dm1q / dm2q / dm3q | Galaxy S23 / S23+ / S23 Ultra | SM-S9110 / SM-S9160 / SM-S9180 · S918U1 | 3 / 3 / 8 | android13-5.15 |
| **S24** | e1q / e2q / e3q | Galaxy S24 / S24+ / S24 Ultra | SM-S9210 / SM-S9260 / SM-S9280·B·U1 | 4 / 3 / 13 | android14-6.1 |
| **S25** | pa1q / pa2q / pa3q / psq | Galaxy S25 / S25+ / S25 Ultra / S25 Edge | SM-S9310 / S9360 / S9380·B·N·U / S9370 | 4 / 1 / 23 / 3 | android15-6.6 |
| **S26** | m1q / m2q / m3q | Galaxy S26 / S26+ / S26 Ultra | SM-S9420·U1 / S9470 / S9480 | 2 / 1 / 2 | android16-6.12 |
| **Z Flip** | b5q / b6q / b7q | Z Flip5 / Flip6 / Flip7 | SM-F7310·N·U / F7410·B·U / F7660 | 4 / 4 / 1 | 13-5.15 / 14-6.1 / 15-6.6 |
| **Z Fold** | q5q / q6q / q7q | Z Fold5 / Fold6 / Fold7 · W26 | SM-F9460·N / F9560·U / F9660·B·U1 · W9026 | 3 / 2 / 7 | 13-5.15 / 14-6.1 / 15-6.6 |
| **W Series** | w9025 | Galaxy W25 | SM-W9025 | 2 | android14-6.1 |
| **Tablet** | gts9u | Galaxy Tab S9 Ultra | SM-X910 | 1 | android13-5.15 |

> KMI determines the “series”: `5.15 → S23` / `6.1 → S24` / `6.6 → S25` / `6.12 → S26`. The series determines which **root helper** to use;
> **ksud does not have separate files per series**; both variants use a unified version that embeds all KMIs (KSU → `ksud-samsung-multi-kdp`; Next → `ksud-samsung-multi-kdp-next`).

---

## Prerequisites

1. **Install Shizuku**: Download from https://shizuku.rikka.app/
2. **Start Shizuku service**:
   - Method 1: Wireless debugging (Android 11+, phone Settings → Developer options → Wireless debugging)
   - Method 2: USB to PC with `adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh`
3. **Grant this app**: Authorize this app in Shizuku

> DF chain does not depend on Shizuku; SRK chain (including custom payload import) requires Shizuku ready.

## How It Works

```
┌────────────────────────────────────────────────────────────┐
│                 Samsung Root Kit App (v1.0.0)            │
│                                                          │
│  ┌───────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   UI Layer  │  │  PayloadMgr  │  │  DfRootManager    │  │
│  │ (Compose) │  │ (extract/match)│  │ (DF orchestration+3strike)│  │
│  └───────────┘  └──────────────┘  └──────────────────┘  │
│        │              │                    │              │
│        ▼              ▼                    ▼              │
│  ┌─────────────────────────────┐   ┌──────────────────┐  │
│  │ ① DF Chain (Preferred)     │   │ ② SRK Chain (Fallback) │  │
│  │ DirtyFrag engine libexp.so   │   │ RootExecutor      │  │
│  │ (fast escalation)            │   │ CVE-2026-43499    │  │
│  └────────────┬──────────────┘   └─────────┬─────────┘  │
└───────────────┼───────────────────────────┼─────────────┘
                 ▼                            ▼
       ┌───────────────────┐       ┌───────────────────┐
       │ DF success → Complete   │       │ Shizuku (shell)    │
       │ (fast, no DFE)        │       │ UID=2000 = adb     │
       └───────────────────┘       └─────────┬─────────┘
                                              ▼
                                   ┌───────────────────┐
                                   │ SRK success → DFE   │
                                   │ persistence config  │
                                   └───────────────────┘
```

### Execution Flow (SRK Chain, consistent with run_root.sh)

1. **Safety confirmation** → User confirms risks
2. **Shizuku check** → Ensure permissions ready
3. **Variant × Series determination** → Parse series and log (both KSU / Next cover full S23–S26 series)
4. **Device matching** → Auto-read `ro.build.fingerprint` to match payload
5. **KMI detection** → Determine series and select corresponding root helper (ksud uses variant unified version)
6. **Push files** → payload / root helper / ksud → `/data/local/tmp/` (SHA-256 verified per file before push)
7. **chmod 755** → Set executable permissions
8. **Warmup** → 400 times `/system/bin/true`
9. **Trigger Exploit** → `LD_PRELOAD=payload /system/bin/true`
10. **Verify Root** → Confirm `uid=0(root)`, and record escalation time
11. **late-load kernel module** → First **stage ksud**, then single `--late-load` (no retry)
12. **Install Manager** → `pm install` the corresponding variant Manager APK (non-critical path; failure does not affect root result)
13. **Enter persistence configuration** → After root success, guide configuration of DFReroot persistence (boot auto-start / auto soft-reboot / variant)

## Built-in Resources

`assets/` contains 102+ files, approximately 56 MB uncompressed:

| Path | Content | Size |
|---|---|---|
| `payloads.list` | Device metadata JSON (94 targets) | 71 KB |
| `SHA256SUMS.txt` | SHA-256 list of all assets (98 entries) | 10 KB |
| `payload/<firmware>/<profileId>__payload` | 85 vulnerability payloads (adapted per firmware) | 7.38 MB |
| `dfreroot/` | Embedded DFReroot v2.2.0 integration APK (persistence chain) | 11.8 MB |
| `dfroot/` | DF chain Next path wrapper scripts (`ksud_wrap.sh` / `ksud_next_wrap.sh`) | — |
| `tools/ksu_tools/` | All KernelSU materials (7 files) | 16.13 MB |
| `tools/ksu_next_tools/` | All KernelSU-Next materials (6 files) | 16.57 MB |

### KernelSU Materials (`tools/ksu_tools/`)

| File | Description |
|---|---|
| `KernelSU_Manager_v3.3.0_32601.apk` | Manager (10.28 MB) |
| `ksud-samsung-multi-kdp` | Unified multi-KMI ksud (single file embedding 8 KMI `kernelsu.ko`, including `android16-6.12`) |
| `root/root-samsung-android{13-5.15,14-6.1,15-6.6,16-6.12}` | 4 root helpers (by series) |
| `patch_map.txt` | Payload patch point records |

### KernelSU-Next Materials (`tools/ksu_next_tools/`)

| File | Description |
|---|---|
| `KernelSU_Next_v3.4.0_33294.apk` | Manager (11.31 MB) |
| `ksud-samsung-multi-kdp-next` | Unified multi-KMI ksud (single file embedding 8 KMI `kernelsu.ko`, including `android16-6.12`) |
| `root/root-samsung-android{13-5.15,14-6.1,15-6.6,16-6.12}-next` | 4 root helpers (by series) |

### Native Layer (`src/main/jni/`)

DF chain's exploit engine `libexp.so` is compiled from in-package source (`exp.c` + `elf_parser.c` + `libcxx.S` + `splicehelper.c`),
and embeds 7 precompiled `dirtyfrag-*.ko` via `.incbin` (covering android12-5.10 ~ android17-6.18, 7 KMIs).
NDK version must remain `27.2.12479018` consistent with the precompiled ko.

## Technical Details

### Asset Integrity Verification

Before execution on App start:

1. Parse `assets/SHA256SUMS.txt` to get the trusted list of “asset relative path → SHA-256”;
2. For the finally selected payload and root helper **read into memory and verify SHA-256 first**; mismatch immediately throws `SecurityException` and aborts;
3. ksud and Manager APK are also verified before push.

Therefore **any tampered or damaged built-in binary cannot be pushed to the device for execution**.

### late-load staging (Important)

`ksud`'s `late_load` module treats `/data/local/tmp/.ksud-stage` as the **already staged ksud** to consume (internally executes `rename(".ksud-stage" → "/data/adb/ksud")`); failure reports:

```
Error: Failed to stage ksud
Caused by: 0: Failed to rename /data/local/tmp/.ksud-stage to /data/adb/ksud
           1: No such file or directory (os error 2)
```

But **ksud itself does not create that file**. There are two versions of the in-package root helper:

| root helper | Has built-in staging? | Description |
|---|---|---|
| 26 840 byte version (S23 / S24) | ✅ Has `stage_ksud_copy()`, creates `.ksud-stage` itself | Self-contained |
| 27 232 byte version (S25 / S26 / some S23 firmware) | ❌ Staging logic removed, binary does not contain `.ksud-stage` | **Must be pre-staged by the caller** |

Therefore the App uniformly performs one staging at the shell layer **before** `--late-load`:

```bash
cp /data/local/tmp/ksud-selected /data/local/tmp/.ksud-stage
chmod 755 /data/local/tmp/.ksud-stage
```

This operation has no side effect on the 26 840 version that has built-in staging (`cp` is an idempotent overwrite); failure only warns and does not interrupt.
**Both KernelSU and KernelSU-Next paths execute this step**.

### 3-strike Failure Protection (DF Chain)

- Only counted when DF chain **actually ran and failed on this firmware** (rc=1/2/3); “already injected” (rc=9) and “chain not run” (rc=-1) are not counted
- **3 consecutive failures** ⇒ auto-disable DF chain master switch, home page button falls back to SRK chain entry (prevents infinite reboot loop)
- **fail-open**: counter write failure does not disable the master switch; **success resets immediately** (including boot auto-start success path)
- Record bound to firmware (`Build.VERSION.INCREMENTAL`); auto-unlock after OTA; storage uses DE (device-protected) area so writes during lock screen are not mismatched

### Two Sets of Materials Fully Isolated

Retrieved separately by variant; paths do not cross:

| Item | KernelSU | KernelSU-Next |
|---|---|---|
| ksud | `tools/ksu_tools/ksud-samsung-multi-kdp` | `tools/ksu_next_tools/ksud-samsung-multi-kdp-next` |
| root helper | `tools/ksu_tools/root/root-samsung-<kmi>` | `tools/ksu_next_tools/root/root-samsung-<kmi>-next` |
| Manager APK | `tools/ksu_tools/KernelSU_Manager_*.apk` | `tools/ksu_next_tools/KernelSU_Next_*.apk` |
| Kernel module criterion | `kernelsu` / `samsung_kernelsu` / `ksu` | `kernelsu_next` (priority check) |

> root helper is stored shared by “**series (KMI) + variant**”; among them, KernelSU-Next's S24 / S25 / S26 root helpers have **identical content** to the KernelSU versions (same hash, stored independently named by variant).

### Shizuku Permissions

Execute shell commands via `Shizuku.newProcess()`, permissions equivalent to `adb shell`:

- Can read/write `/data/local/tmp/`
- Can execute `chmod`, `pm install`, etc.
- Can set environment variables (`S25U_KSUD_PATH`, `LD_PRELOAD`, etc.)

### File Push

Because Shizuku does not support `adb push`, raw bytes are transferred directly via `cat` + stdin:

- Read local file as `byte[]`
- Write to device in chunks via `cat > '<remote>'` (first chunk `>`, subsequent `>>` append)
- No base64 encoding overhead, high transfer efficiency

## Security Notes

- Root is **in-memory**: lost after reboot; re-run the App to regain (DF chain boot auto-start can automatically re-escalate on each boot)
- KNOX e-fuse trip is irreversible (Secure Folder / Samsung Pay / warranty void)
- **After root, do not flash modules that modify partitions or reflash Magisk — will brick!**
- Release package enables R8 obfuscation + resource shrinking + string encryption (StringFog)
- This app does not collect or tamper with personal privacy data

## Acknowledgments

This project is based on the following open-source work, with thanks (consistent with the APP “About” page):

- [KernelSU](https://kernelsu.org/) — Kernel-level ROOT solution
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) — Kernel-level ROOT solution
- [DFRoot by @diabl0w](https://github.com/diabl0w/DFRoot) — Reference for DF chain escalation implementation
- [DFReroot by @polygraphene](https://github.com/polygraphene/DFReroot) — Persistence (DFE) solution; this project embeds its **v2.2.0**

Most payload files used for Root were collected from the internet; thanks to the original authors for their contributions, and thanks to the device owners who participated in adaptation and testing.

## Disclaimer

For learning and research use only. Using this tool may cause:

- Device KNOX may trip
- Warranty void
- Some apps (banking, payment, etc.) may not run
- Device instability or bricking

Use constitutes acceptance of all risks.

## Changelog

### v1.0.0 (2026-10-14 · GitHub first public release)

**First public release version**

- **Dual-chain escalation architecture**: DF chain (DirtyFrag, embedded DFReroot **v2.2.0**) preferred escalation; failure auto-fallback to SRK chain (CVE-2026-43499 + Shizuku); successful SRK chain guides into DFE persistence configuration
- **Firmware-level payload adaptation**: built-in 21 board names / 94 firmware configs / 85 payloads, covering full Galaxy S23–S26 series, Z Flip5–7, Z Fold5–7, W25/W26, Tab S9 Ultra; custom firmware supports SAF import of payload
- **3-strike failure protection**: 3 consecutive DF chain failures auto-disable and fall back to SRK chain, fail-open + success reset + auto-unlock after OTA
- **Asset integrity verification** (98 SHA-256 entries), **breakpoint resume** (variant binding), **escalation timing statistics**, **signature self-verification + anti-debug guards**
- KernelSU v3.3.0 / KernelSU-Next v3.4.0 dual-variant materials, unified multi-KMI ksud (including android16-6.12)
- Version numbering system reset starting from this version; all future updates increment from 1.0.0; pre-release internal version history see [docs/CHANGELOG_HISTORY.md](docs/CHANGELOG_HISTORY.md)
