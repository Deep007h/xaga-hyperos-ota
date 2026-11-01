# Xiaomi HyperOS Port for Redmi K50i / POCO X4 GT (`xaga`)

[![Device](https://img.shields.io/badge/Device-Redmi%20K50i%20%2F%20POCO%20X4%20GT-blue.svg)](https://github.com/Deep007h/xaga-hyperos-ota)
[![Maintainer](https://img.shields.io/badge/Maintainer-deep009h-brightgreen.svg)](https://github.com/Deep007h)
[![Android](https://img.shields.io/badge/Android-14%20%2F%2015-orange.svg)](https://github.com/Deep007h/xaga-hyperos-ota)
[![HyperOS](https://img.shields.io/badge/HyperOS-3.0%20%2F%20v1.2-purple.svg)](https://github.com/Deep007h/xaga-hyperos-ota)

Official Over-The-Air (OTA) update delivery repository for the customized **Xiaomi HyperOS** ROM for Redmi K50i 5G and POCO X4 GT (`xaga` / `xagain` / `xagapro`).

---

## 📱 Device Specifications

| Feature | Specification |
| :--- | :--- |
| **Device Model** | Redmi K50i 5G / POCO X4 GT / Redmi Note 11T Pro |
| **Codename** | `xaga` / `xagain` / `xagapro` |
| **SoC** | MediaTek Dimensity 8100 (5nm TSMC) |
| **Display** | 6.6" 144Hz / 120Hz IPS LCD (20.5:9, 1080 x 2460) |
| **Maintainer** | **deep009h** |

---

## ✨ ROM Highlights & Enhancements

- **Native HyperOS 3.0 System Updater**:
  - Built directly into the OS (`/product/priv-app/Updater/Updater.apk`).
  - Automatically launches when tapping the HyperOS version card in **Settings $\rightarrow$ About phone**.
  - Fetches changelogs, compares versions, and downloads packages directly from this GitHub Releases repository.
  - Native 1080x2460 rendering at 120Hz/144Hz with zero jitter.
- **Gaming & Performance Unlocks**:
  - Global **Xiaomi WildBoost (狂暴引擎)** unlocked across all regions.
  - 120 FPS high refresh rate unlocked across major competitive titles.
  - Control Center **Performance Mode** toggle enabled.
  - Game Turbo voice changer and touch sampling boost.
- **Audio & Visuals**:
  - Full hardware Dolby Atmos spatial audio enhancement.
  - Google Photos unlimited original quality storage spoofing (via isolated Zygisk add-on).
- **Memory & Multitasking**:
  - 10GB Dynamic ZRAM with zstd compression.
  - Kernel writeback alarms disabled for zero idle battery drain.

---

## 🔄 How OTA Updates Work

Updates are distributed through **GitHub Releases** on this repository:
1. When a new release tag (e.g. `v3.0.1` or `v1.3`) is published, the on-device **System updater** queries `https://api.github.com/repos/Deep007h/xaga-hyperos-ota/releases/latest`.
2. The app parses the release notes (formatted as HyperOS feature highlights) and file size.
3. Tapping **Download update** downloads the package to `/sdcard/Download/`.
4. Tapping **Install update** installs the update safely without wiping user data.

---

## ⚡ Flashing & Installation

### Dirty Flash (Keep All User Data - No Wipe Required)
Minor updates can be dirty flashed without wiping personal data:
- **Linux**: Run `./flash_linux.sh` and select option **1** (`Keep Data`).
- **Windows**: Run `flash_windows.bat` and select option **1** (`Keep Data`).

---

## 👤 Credits & Maintainer
- **Developer & Maintainer**: `deep009h`
