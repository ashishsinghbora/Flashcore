<div align="center">

# ⚡ FlashCore

**Non-root bootable USB creator for Android via USB OTG and raw SCSI Bulk-Only Transport.**

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL_v3-blue.svg?style=flat-square)](LICENSE)
[![CI](https://github.com/ashishsinghbora/Flashcore/actions/workflows/ci.yml/badge.svg)](https://github.com/ashishsinghbora/Flashcore/actions/workflows/ci.yml)
[![Platform](https://img.shields.io/badge/Platform-Android_8.0%2B-green.svg?style=flat-square)](https://developer.android.com)
[![JDK](https://img.shields.io/badge/JDK-21-red.svg?style=flat-square)](https://adoptium.net)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2%2B-purple.svg?style=flat-square)](https://kotlinlang.org)
[![Tests](https://img.shields.io/badge/Tests-190%20Automated%20Test%20Methods-blue.svg?style=flat-square)](#automated-test-suite-details)
[![Hardware Validation](https://img.shields.io/badge/Hardware%20Validation-Pending-yellow.svg?style=flat-square)](LIMITATIONS.md)

[Architecture](ARCHITECTURE.md) • [Feature Status](#-feature-status-matrix) • [Build & Test](#-building-and-testing-from-source) • [Limitations](LIMITATIONS.md) • [Reproducible Builds](REPRODUCIBLE_BUILDS.md) • [Security](SECURITY.md) • [Contributing](CONTRIBUTING.md)

</div>

---

## Overview

**FlashCore** turns an Android device into a non-root PC rescue toolkit by talking directly to USB flash drives over USB OTG using Android's USB Host API and SCSI Bulk-Only Transport (BOT).

### Engineering Philosophy: Evidence Over Claims
Flashing operating systems over USB OTG is low-level, high-consequence systems work. FlashCore separates software verification from empirical hardware testing:
> *"Never claim production-grade reliability without concrete physical hardware validation. Code and test-suite verification must be separated clearly from real-world device and firmware compatibility."*

---

## Architecture

FlashCore enforces a downward dependency flow where UI components never talk to USB hardware directly:

```mermaid
flowchart TD
    UI["Jetpack Compose UI & ViewModel\n(ui/)"] --> Service["FlashForegroundService\n(service/)"]
    UI --> Engine["Flash Engine & FSM\n(flasher/fsm/, flasher/safety/)"]
    Service --> Engine

    Engine --> Linux["LinuxRawDdStrategy"]
    Engine --> Win["WindowsUefiStrategy"]
    Engine --> Ventoy["VentoyStrategy"]

    Linux --> Verify["FlashVerifier & ChecksumValidator"]
    Win --> ISO["ISO9660 / Joliet Reader (iso/)"]
    Win --> FAT["FAT32 Writer (fat32/)"]
    Win --> Part["MBR / GPT Engine (partition/)"]
    Ventoy --> FAT
    Ventoy --> Part

    FAT --> Block["BlockDevice Interface (block/)"]
    Part --> Block
    Verify --> Block
    Linux --> Block

    Block --> USB["UsbMassStorageDriver & SCSI BOT\n(usb/, scsi/)"]
    Block --> TestDev["Memory / File / FaultInjecting\nTest Doubles"]
    USB --> HW["Physical USB Drive (OTG)"]
```

For full technical specifications, see [`ARCHITECTURE.md`](ARCHITECTURE.md).

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Language & Runtime | Kotlin 2.2+, JDK 21 (Temurin) | Single module `:app` under `com.ashishsinghbora.flashcore` |
| Platform | Android 8.0+ (API 26 min, API 36 target) | Android USB Host API & `dataSync` Foreground Service |
| UI | Jetpack Compose | `app/src/main/java/com/ashishsinghbora/flashcore/ui/` |
| Low-Level I/O | Custom SCSI BOT, MBR/GPT, ISO9660/Joliet, FAT32 | `scsi/`, `usb/`, `partition/`, `iso/`, `fat32/` |
| Streaming & Buffers | `DirectRingBuffer`, `WimChunker`, `RollingChecksumEngine` | `dsa/` (heap staging copy still required by Android USB API) |
| Testing | JUnit, Robolectric, `FaultInjectingBlockDevice` | 189 unit/Robolectric tests + 1 instrumentation test |
| CI / Security | GitHub Actions (`ci.yml`, `codeql.yml`, `release.yml`) | Lint, unit tests, claims audit, Debug/Release APK assembly |

---

## Feature Status Matrix

| Component | Implementation | Software Tests | Hardware Validation | Current Status | Known Limitations | Evidence |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **Linux Hybrid (Raw DD)** | Implemented | 13 unit tests in `LinuxFlashingPipelineTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Requires hybrid ISOs (MBR/GPT at Sector 0); controller write drops and OTG disconnect quirks not validated on physical media | [`LinuxRawDdStrategy.kt`](app/src/main/java/com/ashishsinghbora/flashcore/flasher/strategies/LinuxRawDdStrategy.kt), [`LinuxFlashingPipelineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/LinuxFlashingPipelineTest.kt) |
| **Windows UEFI Flasher** | Implemented | 8 unit tests in `WindowsUefiPipelineTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Boot compatibility across diverse PC UEFI motherboards, split SWM discovery, and Secure Boot implementations not validated on physical media | [`WindowsUefiStrategy.kt`](app/src/main/java/com/ashishsinghbora/flashcore/flasher/strategies/WindowsUefiStrategy.kt), [`WindowsUefiPipelineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/WindowsUefiPipelineTest.kt) |
| **Ventoy Multi-Boot Engine** | Implemented | 9 unit tests in `VentoyPipelineTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Dual-partition geometry verified in software; physical PC bootloader execution across legacy BIOS / UEFI motherboards not validated on physical media | [`VentoyStrategy.kt`](app/src/main/java/com/ashishsinghbora/flashcore/flasher/strategies/VentoyStrategy.kt), [`VentoyPipelineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/VentoyPipelineTest.kt) |
| **Non-Root USB Mass Storage Driver** | Implemented | 43 unit tests in `UsbBulkTransferHandlerTest`, `UsbMassStorageDriverTest`, `ScsiSenseParserTest`, & `ScsiCheckConditionTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Android USB API requires heap staging copy (`ByteArray`); caller short transfer validation on timeout gap; >2 TiB commands untested on physical media | [`UsbMassStorageDriver.kt`](app/src/main/java/com/ashishsinghbora/flashcore/usb/UsbMassStorageDriver.kt), [`UsbBulkTransferHandlerTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/UsbBulkTransferHandlerTest.kt) |
| **Target Read-Back Verification** | Implemented | Unit/mock tests in `LinuxFlashingPipelineTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Target-sector read-back verification engine; software validation performed against block-device test doubles, physical-media validation pending | [`FlashVerifier.kt`](app/src/main/java/com/ashishsinghbora/flashcore/flasher/verification/FlashVerifier.kt), [`LinuxFlashingPipelineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/LinuxFlashingPipelineTest.kt) |
| **Block Device Test Framework** | Implemented | 37 unit tests in `BlockDeviceFrameworkTest` | N/A (Software Test Double) | 🟢 **Implemented — software tested** | In-memory sparse, file-backed, and fault-injecting simulation; does not emulate physical controller hangs, power drops, or bus resets | [`BlockDevice.kt`](app/src/main/java/com/ashishsinghbora/flashcore/block/BlockDevice.kt), [`BlockDeviceFrameworkTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/BlockDeviceFrameworkTest.kt) |
| **FAT32 Filesystem Writer** | Implemented | 12 unit tests in `Fat32WriterTest` (incl. 3 write/flush fault-injection tests) | Not validated | 🟢 **Implemented — software tested** | Custom minimal FAT32 engine; validates all metadata read/write/flush return values; lacks fsck/repair and physical OS mount testing | [`Fat32Writer.kt`](app/src/main/java/com/ashishsinghbora/flashcore/fat32/Fat32Writer.kt), [`Fat32WriterTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/Fat32WriterTest.kt) |
| **ISO Filesystem Engine** | Implemented | 6 unit tests in `IsoEngineTest` & `IsoFilesystemReaderTest` | N/A (Software Parser) | 🟢 **Implemented — software tested** | Supports ISO 9660 Level 1/2/3 and Joliet; no Rock Ridge POSIX permissions or pure UDF 2.60 support | [`IsoFilesystemReader.kt`](app/src/main/java/com/ashishsinghbora/flashcore/iso/IsoFilesystemReader.kt), [`IsoEngineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/IsoEngineTest.kt) |
| **Partition Subsystem** | Implemented | 9 unit tests in `PartitionEngineTest` | Not validated | 🟢 **Implemented — software tested** | MBR and GPT layout generation verified in memory; partition table detection not validated on physical drives | [`PartitionEngine.kt`](app/src/main/java/com/ashishsinghbora/flashcore/partition/PartitionEngine.kt), [`PartitionEngineTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/PartitionEngineTest.kt) |
| **Android Production Engineering** | Implemented | 10 Robolectric tests in `AndroidProductionEngineeringTest` | Not validated | 🟡 **Implemented — hardware validation pending** | Foreground service and wake lock tested via Robolectric; physical flash-drive performance and thermal telemetry not validated | [`FlashForegroundService.kt`](app/src/main/java/com/ashishsinghbora/flashcore/service/FlashForegroundService.kt), [`AndroidProductionEngineeringTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/AndroidProductionEngineeringTest.kt) |
| **SPSC Direct Ring Buffer** | Implemented | 2 unit tests in `FlashCoreUnitTest` | Not validated | 🟢 **Implemented — software tested** | Off-heap direct buffers reduce GC churn; USB transfer path still includes a heap staging copy; uses `ReentrantLock` | [`DirectRingBuffer.kt`](app/src/main/java/com/ashishsinghbora/flashcore/dsa/DirectRingBuffer.kt), [`FlashCoreUnitTest.kt`](app/src/test/java/com/ashishsinghbora/flashcore/FlashCoreUnitTest.kt) |
| **CI & Release Infrastructure** | Workflows configured | Configured in `.github/workflows` | Not validated | 🟡 **Configured — no published releases** | CI runs lint, tests, claims audit, and Debug/Release APK builds; no official release tags or published APKs exist yet | [`.github/workflows/ci.yml`](.github/workflows/ci.yml), [`.github/workflows/release.yml`](.github/workflows/release.yml) |

See [`LIMITATIONS.md`](LIMITATIONS.md) for hardware boundaries and firmware caveats.

---

## Project Structure

```text
flashcore/
├── .github/workflows/          # ci.yml, codeql.yml, release.yml, ai-pr-review.yml, autonomous-audit.yml
├── app/
│   ├── src/main/java/com/ashishsinghbora/flashcore/
│   │   ├── block/              # BlockDevice abstraction and test doubles
│   │   ├── dsa/                # DirectRingBuffer, WimChunker, IsoTrieParser, RollingChecksumEngine
│   │   ├── fat32/              # FAT32 formatting, tables, cluster allocator, directory, file writer
│   │   ├── flasher/            # FSM, safety validator, verification, Linux/Windows/Ventoy strategies
│   │   ├── iso/                # ISO 9660 & Joliet filesystem reader, El Torito parser
│   │   ├── partition/          # MBR, GPT, GUID builders, PartitionEngine
│   │   ├── scsi/               # SCSI CDB builder and CBW/CSW protocols
│   │   ├── service/            # Android ForegroundService and wake lock
│   │   ├── ui/                 # Jetpack Compose UI components and ViewModel
│   │   └── usb/                # Android USB Host Mass Storage driver
│   ├── src/test/               # 189 JVM/Robolectric unit tests across 17 files
│   └── src/androidTest/        # 1 Android instrumentation test
└── scripts/                    # audit_claims.py, test_audit_claims.py, automation scripts
```

---

## System Requirements

- **Android Version:** Android 8.0 (API Level 26) or higher (target SDK: API 36).
- **Hardware:** USB On-The-Go (OTG) host controller support.
- **Accessories:** USB Type-C or Micro-USB OTG adapter + USB flash drive.
- **Root Privileges:** **None.** Operates within standard Android user-space USB Host permissions.

---

## Building and Testing from Source

### Prerequisites
1. **JDK 21** (Eclipse Temurin recommended)
2. **Android SDK Platform API 36**
3. **Android Build Tools 36.0.0+**

### Local Verification Pipeline

```bash
# 1. Run Android Lint
./gradlew lint

# 2. Run automated test suite (189 JVM/Robolectric unit tests)
./gradlew test

# 3. Assemble Debug APK
./gradlew assembleDebug

# 4. Assemble Release APK
./gradlew assembleRelease

# 5. Run source/documentation claims audit
python3 scripts/audit_claims.py
python3 scripts/test_audit_claims.py -v
```

### Automated Test Suite Details
The repository contains **190 automated test methods** across 18 test files:
- **189 Unit & Robolectric tests** in `app/src/test` (17 test files): block device doubles, USB bulk transfer validation, SCSI BOT protocol, SCSI CDB/sense parsing, FAT32 formatting/allocation & write-fault handling, ISO 9660 parsing, GPT/MBR partition engines, Linux/Windows/Ventoy strategies, and foreground service lifecycle.
- **1 Instrumentation test** in `app/src/androidTest`: `ExampleInstrumentedTest.kt`.
- **Physical Hardware Tests:** 0 (all tests execute against software abstractions).

---

## Release Engineering & Safety

- **Published Releases:** **None.** No public release tags or signed release APK binaries have been published yet.
- **Reproducibility:** See [`REPRODUCIBLE_BUILDS.md`](REPRODUCIBLE_BUILDS.md).
- **Data Loss Warning:** Flashing permanently overwrites the target USB drive. Always confirm target capacity and serial numbers before flashing.
- **Operational Note:** The scheduled `autonomous-audit.yml` workflow requires a valid `GEMINI_API_KEY` secret (currently fails with `401 UNAUTHENTICATED`, see issue [#40](https://github.com/ashishsinghbora/Flashcore/issues/40)).

---

## Contributing & Governance

- [Contributor Guide](CONTRIBUTING.md)
- [Architecture Blueprint](ARCHITECTURE.md)
- [Technical Limitations](LIMITATIONS.md)
- [Security Policy](SECURITY.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Changelog](CHANGELOG.md)

## License & Attribution

Distributed under the **GNU General Public License v3.0 (GPL-3.0)**. See [`LICENSE`](LICENSE).

- **Ventoy:** Copyright (C) 2019-2024 longpanda (`admin@ventoy.net`), GPL-3.0 — [github.com/ventoy/Ventoy](https://github.com/ventoy/Ventoy).
- **GRUB2:** Copyright (C) Free Software Foundation, Inc., GPL-3.0.
- **Disclaimer:** FlashCore is an independent open-source project and is not affiliated with or endorsed by Microsoft, Canonical, or Ventoy.
