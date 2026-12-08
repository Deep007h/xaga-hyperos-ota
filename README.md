# Xiaomi HyperOS 3 Port for Redmi K50i / POCO X4 GT (`xaga`)

[![Device](https://img.shields.io/badge/Device-Redmi%20K50i%20%2F%20POCO%20X4%20GT-blue.svg)](https://github.com/Deep007h/xaga-hyperos-ota)
[![Maintainer](https://img.shields.io/badge/Maintainer-Deep007h-brightgreen.svg)](https://github.com/Deep007h)
[![Android](https://img.shields.io/badge/Android-15%20%7C%20HyperOS%203-orange.svg)](https://github.com/Deep007h/xaga-hyperos-ota)

Official Virtual A/B Over-The-Air (OTA) update repository for the customized **Xiaomi HyperOS 3** ROM (`OS3.0.3.0.VLHCNXM`) by **Deep007h** for Redmi K50i 5G / POCO X4 GT (`xaga` / `xagain` / `xagapro`).

---

## 📱 Native Virtual A/B GitHub Updater

- Built directly into the ROM at `/system_ext/priv-app/Updater/Updater.apk` (`com.android.updater`, SELinux domain `updater`).
- Opens automatically from **Settings → About phone → HyperOS version** or from the **System updater** launcher icon.
- Queries `ota.json` & GitHub Releases on `Deep007h/xaga-hyperos-ota`.
- Downloads single `.zip` or multi-part `.partXX` packages (for >2 GiB full OTAs), verifies SHA-256, and streams AOSP `CrAU` v2 `payload.bin` directly into `android.os.UpdateEngine` using the embedded signing certificate in `/system/etc/security/otacerts.zip` — **no custom recovery or root required**.

---

## 🛠️ Publishing New OTA Updates (Maintainer)

Use `Tools/ota_builder/build_ota.py` inside the ROM package:

```bash
export GITHUB_TOKEN="your_github_pat"
python3 Tools/ota_builder/build_ota.py \
  --from-rom-dir "/path/to/v1.2_Final_Hyper3" \
  --version v1.3 \
  --version-code 130 \
  --title "Xiaomi HyperOS 3 v1.3" \
  --changelog "- Your release notes here" \
  --publish
```
