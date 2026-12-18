<div align="center">

<img src="./assets/banner.png" alt="iRinOS 27 — Bare-metal iOS 27.2 on POCO X7 Pro (rodin)" width="100%" />

<br />
<br />

<h1>iRinOS 27</h1>

<p><strong>Bare-metal iOS 27.2 (Darwin 27.2 / XNU 12377.121.6) on the POCO X7 Pro (<code>rodin</code> / MediaTek Dimensity 8400-Ultra)</strong></p>

<p>
  <a href="https://t.me/yuriprojects_updates">
    <img src="https://img.shields.io/badge/Telegram-Updates-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Updates" />
  </a>
  <a href="https://t.me/yuriprojects_chat">
    <img src="https://img.shields.io/badge/Telegram-Chat-1E293B?style=for-the-badge&logo=telegram&logoColor=26A5E4" alt="Telegram Chat" />
  </a>
  <img src="https://img.shields.io/badge/Darwin-27.2%20(24B119)-111111?style=for-the-badge&logo=apple&logoColor=white" alt="Darwin 27.2" />
  <img src="https://img.shields.io/badge/Kernel-XNU%2012377.121.6-0F172A?style=for-the-badge" alt="XNU 12377.121.6" />
  <img src="https://img.shields.io/badge/SoC-MT6899%20%7C%20Dimensity%208400--Ultra-0F766E?style=for-the-badge" alt="MT6899" />
</p>

<p>
  <a href="#hardware-support-matrix">Hardware Matrix</a> ·
  <a href="#boot-chain-architecture">Boot Chain</a> ·
  <a href="#dual-boot-storage-layout">Dual-Boot Layout</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="./BUILDING.md">Build Guide</a> ·
  <a href="https://hakios-developers.com/">HakiOS Registry</a>
</p>

</div>

---

## Overview

**iRinOS 27** is an experimental bare-metal port of Apple's open-source **XNU `12377.121.6`** kernel and **iOS 27.2 (`24B119`)** user space to the **POCO X7 Pro (`rodin` / `MT6899`)**, built on the [HakiOS](https://github.com/oosexgang/hakios-xnu-kernel) architecture.

The port is built for **A/B dual-booting** so your Android daily driver stays intact: **Scarlet OS v2.0** (Android) remains untouched on **slot `a`** (`userdata` `447.4 GiB`), while **iRinOS 27** runs independently from **slot `b`** on a dedicated `32.0 GiB` `darwin` APFS partition (`sdc94`) on UFS `LUN 2`.

> **Important Notice (Bring Your Own IPSW):**
> This repository contains **zero** Apple copyrighted binaries, IPSWs, decrypted caches, or system images. You must supply or stream-decrypt your own `iPhone12,1` iOS 27.2 (`24B119`) IPSW locally. Carving the `darwin` partition requires shrinking and reformatting Android `userdata` — always back up personal files and critical partitions (`nvram`, `nvdata`, `persist`, `boot_a`, `init_boot_a`, `vbmeta_a`, `lk_a`) before modifying GPT.

---

## Hardware Support Matrix

| Subsystem | Hardware Component (`rodin` / `MT6899`) | Status | Verified Hardware Details |
| --- | --- | --- | --- |
| **Kernel Boot** | Apple XNU `12377.121.6` (`arm64`) | **Working** | Boots bare-metal to `/sbin/launchd` (`PID 1`) with zero set/way cache ops |
| **CPU / SMP** | 8× Arm Cortex-A725 (`MT6899`) | **Working** | All 8 big cores online via PSCI SMP (`cpus=8`, `small_cores_after=0`) |
| **Memory** | LPDDR5X DRAM | **Working** | `5007 MB` mapped cleanly (`0x1c0000000..0x300000000`) |
| **Display / Backlight** | `1220×2712` OLED Panel + Panel BL | **Working** | `1220x2712` OLED `MiniIOMobileFramebuffer` + panel backlight control (`backlight=2`, `bl_level=1000`, `bl_floor=32`) |
| **Storage** | Samsung UFS 4.0 (`0x112b0000`) | **Working (RO)** | `DME_LINKSTARTUP` try 1, `fDeviceInit` `0 ms`, `LUN 2` GPT verified, LBA-clamped read-only `/dev/ufs_darwin` driver active |
| **Buttons** | MediaTek `MT6363` SPMI PMIC | **Working** | `POWER`, `VOL_UP`, and `VOL_DOWN` verified live via `spmi@1cc04000` |
| **Touchscreen** | Goodix Berlin-D `GT9916K` (`spi1@11011800`) | **Working** | `MT6368` `vtp` 1.8V + `GPIO 73` AVDD + `thp-diff` (`18×40`) tracking mapped to `1220×2712`, zero idle ghost touches |
| **iOS 27 `SpringBoard`** | Darwin `27.2` (`24B119`) | **Working** | Live boot on `32 GiB` `darwin` APFS partition (`sdc94`) via `system27-prune.apfs`, dual-booted alongside Scarlet OS v2.0 on slot `a` / iRinOS 27 on slot `b` |
| **Dual-Boot** | A/B Slots (`slot a` / `slot b`) | **Working (Fastboot Slot Switch)** | Scarlet OS v2.0 on slot `a` (`userdata` `447.4 GiB`) + iRinOS 27 on slot `b` (`darwin` `32.0 GiB` `sdc94`); on-device boot picker planned next after GPU |
| **GPU / Metal** | Arm Mali-G720 MC7 (Arch 12.8) | **In Progress (Phase 4B-2 Full 3D Triangle Rendering Verified)** | Mesa 26.2.6 Panfrost `v12` rendered all 8,192 expected triangle pixels on the first submit (`nc=8192 fs=8192 px=ff0000ff/ff3366cc poll=0`). In `mali.c`, setting MMU shareability to `SH=11` with `0x8f` and `INA_BITS=0x420001c6` fixed shader-to-tiler visibility. Live userspace Panthor `mali_test: PASS 3/3 q=4 flush=1 sh=600df00d mk=9a55ed00 heap=ok` (`poll=0`) over `HakiosGPU` (`"DRMDriver"="panthor"`), persistent GPUEB/MFG1 + CSF v3.6 MCU (`GPU=c8700010`, GICv3 `JOB` `INTID 680`, `CSG=8`), `LATEST_FLUSH_ID` (`0x13010000`), and live `VOL_UP+VOL_DOWN` GPU telemetry |
| **USB Gadget** | MediaTek USB Controller | **Planned** | Roadmap #3 |
| **Wi-Fi / Bluetooth** | MediaTek ConnSys | **Planned** | Roadmap #5 |
| **Audio / Haptics** | MediaTek Audio / Vibrator | **Planned** | Roadmap #5 |
| **Battery / Fuel Gauge** | `MT6363` Fuel Gauge | **Planned** | Roadmap #5 |

---

## Boot Chain Architecture

```text
MediaTek Preloader + LK (slot b)
  └─► boot_b (hakios-rodin-boot.img)         — U-Boot + MT6899 board & DRAM bring-up
        └─► init_boot_b (HKUB payload <8MiB) — loader-rodin.efi (PAYLOAD_BASE=0xAC000000)
              └─► XNU 12377.121.6 (XNUP)     — 8× Cortex-A725, 5 GB RAM, UFS RO, OLED + BL, MT6363, GT9916K
                    └─► /sbin/launchd (PID 1)
                          ├─► Bring-Up Mode: RAM-only md0 root (zero storage writes)
                          └─► Live iOS 27:   /dev/ufs_darwin (LUN 2 sdc94 32 GiB APFS, MNT_RDONLY) → SpringBoard
```

---

## Dual-Boot Storage Layout

iRinOS 27 coexists with Android on the same UFS 4.0 device via A/B slot separation and LBA-clamped storage isolation on `LUN 2`:

| Slot / OS | Boot Chain Partitions | Root / Data Partition (`LUN 2`) | Size | Notes |
| --- | --- | --- | --- | --- |
| **Slot `a` — Scarlet OS v2.0 (Android)** | `boot_a`, `init_boot_a`, `vbmeta_a`, `lk_a` | `userdata` | `447.4 GiB` | Untouched Android daily driver |
| **Slot `b` — iRinOS 27 (iOS 27.2)** | `boot_b`, `init_boot_b` | `darwin` (`sdc94`, APFS) | `32.0 GiB` | Hosts `system27-prune.apfs`; mounted read-only via LBA-clamped `/dev/ufs_darwin` |

Switch active OS from fastboot:

```sh
fastboot set_active a   # Boot Scarlet OS v2.0 (Android)
fastboot set_active b   # Boot iRinOS 27 (iOS 27.2)
fastboot reboot
```

An on-device touch/button boot picker is planned next after GPU bring-up so switching OSes no longer requires a host PC.

---

## Roadmap

Active bring-up milestones in priority order:

1. **GPU Acceleration** — Phase 4B-1 userspace Panthor and Phase 4B-2 full 3D triangle rendering are complete on Mali-G720 MC7 (`GPU_ID 0xc8700010`). `mali_draw_test` passed on hardware with `vs=4`, `fs=8192` and `poll=0`. Phase 4B-3 is next, starting with an isolated `HakiosMetal.bundle` draw test before building the `--prune --metal` APFS image.
2. **On-Device Boot Picker** — Interactive A/B OS selector on-device using the working OLED framebuffer and `GT9916K` touch / `MT6363` buttons.
3. **USB Gadget** — Bring up USB device mode for host connectivity, debugging, and data transport.
4. **LBA-Clamped RW UFS** — Enable safe read/write UFS support strictly clamped to the `darwin` (`sdc94`) partition LBA range while protecting Android partitions.
5. **ConnSys Wi-Fi/BT + Audio + Fuel Gauge** — Bring up MediaTek ConnSys Wi-Fi/Bluetooth, audio/haptics, and `MT6363` battery fuel gauge.
