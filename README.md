<div align="center">

<img src="assets/hyperos3_banner.jpg" alt="Xiaomi HyperOS 3 for Redmi K50i / POCO X4 GT" width="100%" />

<br />

# Xiaomi HyperOS 3 • `xaga` / `xagain` / `xagapro`

[![Device](https://img.shields.io/badge/Device-Redmi%20K50i%20%2F%20POCO%20X4%20GT-2D68FF?style=for-the-badge&logo=xiaomi&logoColor=white)](https://github.com/Deep007h/xaga-hyperos-ota)
[![Maintainer](https://img.shields.io/badge/Maintainer-deep007h-10B981?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Deep007h)
[![Android](https://img.shields.io/badge/Android-15%20(SDK%2035)-3DDC84?style=for-the-badge&logo=android&logoColor=black)](https://github.com/Deep007h/xaga-hyperos-ota)
[![HyperOS](https://img.shields.io/badge/HyperOS-3.0%20%7C%20v1.2-7C3AED?style=for-the-badge)](https://github.com/Deep007h/xaga-hyperos-ota)
[![OTA](https://img.shields.io/badge/OTA-Virtual%20A%2FB%20UpdateEngine-0EA5E9?style=for-the-badge)](https://github.com/Deep007h/xaga-hyperos-ota)

Official Over-The-Air (OTA) update feed and build documentation for the customized **Xiaomi HyperOS 3** ROM (`OS3.0.3.0.VLHCNXM`) maintained by **deep007h**.

</div>

---

## 📱 Device Specifications

| Component | Details |
| :--- | :--- |
| **Devices Supported** | Redmi K50i 5G • POCO X4 GT • Redmi Note 11T Pro (`xaga` / `xagain` / `xagapro`) |
| **ROM Base** | Xiaomi HyperOS 3 (`OS3.0.3.0.VLHCNXM`, Android 15 / SDK 35) |
| **SoC & GPU** | MediaTek Dimensity 8100 (`MT6895`) • Mali-G610 MC6 |
| **Display Pipeline** | 6.6" 144 Hz IPS LCD (`1080 × 2460`) • Tuned 144 Hz SurfaceFlinger budgets |
| **Partition Scheme** | Dynamic Virtual A/B (`EROFS` + `UpdateEngine`) |
| **Maintainer** | **deep007h** |

---

## 🚀 Virtual A/B GitHub OTA System

<div align="center">
<img src="assets/hyperos3_ota_flow.jpg" alt="HyperOS 3 Virtual A/B GitHub OTA Pipeline" width="100%" />
</div>

<br />

- **Built Straight Into the ROM**: Installed at `/system_ext/priv-app/Updater/Updater.apk` (`com.android.updater`, SELinux `updater` domain).
- **Native Settings Entry**: Opens directly when tapping the HyperOS version card in **Settings → About phone**, or from the **System updater** app icon.
- **No Custom Recovery or Root Needed**: Downloads signed `CrAU` v2 `payload.bin` packages (single ZIP or multi-part `.partXX` archives for `> 2 GiB` full ROM updates), verifies SHA-256 + `/system/etc/security/otacerts.zip` RSA-2048 signatures, writes to the inactive slot via `android.os.UpdateEngine`, and prompts to reboot cleanly.
- **Background Update Checks**: Schedules periodic 12-hour checks and supports **Local ZIP** installation right from the top bar.

---

## ✨ Key ROM Highlights (`v1.2`)

- **Multilingual & Localization**: 48 custom `Hyper3Lang_*` runtime resource overlays (`RRO`) for full system and HyperOS app localization.
- **144 Hz Fluidity & Performance**:
  - Unlocked 144 Hz default / peak refresh rate (`144 Hz`) with tuned `debug.sf.144_fps.*` phase durations (`2.8 ms` SF / `3.8 ms` app) inside the `6.94 ms` frame window.
  - ART `arm64` variant tuned to `cortex-a76`, all-core (`0–7`) 8-thread `dex2oat`, and `USAP` pool enabled.
  - Overlapping memory/boost trackers (`spc.process.tracker`, `perf_scenario_recognition`) and unused MTK AI PQ overhead trimmed.
- **Power & Debloat**:
  - Disabled noisy background telemetry/crash daemons (`mobile_log_d`, `connsyslogger`, `charge_logger`, `misight`, `qadaemon`, `fdpp`, `hypsys_system`, `aee_aed*`) and stripped unused system bloatware.
  - Pre-granted WallpaperOS3 & ThemeManager storage/media permissions and `MIUIOP` rules for out-of-the-box custom wallpaper support.

---

## ⚡ Initial Fastboot Installation

1. Extract the ROM package and boot your device into **Fastboot mode** (`Vol- + Power`).
2. Run the English-only, streamlined flash script for your OS:
   - **Linux**: `chmod +x Fastboot_Linux_Flash_Script.sh && ./Fastboot_Linux_Flash_Script.sh`
   - **Windows**: Double-click `Fastboot_Windows_Flash_script.bat`
3. Choose:
   - `1) Keep Data` — Dirty flash / upgrade without wiping userdata.
   - `2) Format Data` — Clean flash (recommended when switching ROM bases).

---

## 🛠️ Building & Publishing OTA Releases (Maintainer)

Inside the ROM directory, use `Tools/ota_builder/build_ota.py`:

```bash
export GITHUB_TOKEN="your_github_pat"
python3 Tools/ota_builder/build_ota.py \
  --from-rom-dir "/path/to/v1.2_Final_Hyper3" \
  --version v1.3 \
  --version-code 130 \
  --title "Xiaomi HyperOS 3 v1.3" \
  --changelog "- Release highlights here" \
  --publish
```

> **Note**: Fastboot scripts flash slot `_a`. Make sure your first published OTA (`v1.3`) is a **full OTA** (without `--partial`) so slot `_b` receives all dynamic partitions, `boot`, `vendor_boot`, `dtbo`, and `vbmeta` cleanly.

---

<div align="center">

**Maintained with ❤️ by [deep007h](https://github.com/Deep007h)**

</div>
