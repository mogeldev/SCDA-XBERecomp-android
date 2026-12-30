# Splinter Cell: Double Agent — Android

[![Build Status](https://github.com/mogeldev/SCDA-XBERecomp-android/actions/workflows/build.yml/badge.svg)](https://github.com/mogeldev/SCDA-XBERecomp-android/actions/workflows/build.yml)

Unofficial **original Xbox → Android** port using static recompilation, Vulkan and SDL3. **Campaign only.** Controller recommended; touch controls available.

> **Coming from 1.0.0 or earlier?** 1.1.0 is signed with a new key and cannot install over it. Uninstalling deletes saves and settings, so [back up your saves first](https://github.com/mogeldev/SCDA-XBERecomp-android/releases/tag/v1.1.0).

**[Download](https://github.com/mogeldev/SCDA-XBERecomp-android/releases) · [Player guide / Wiki](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki) · [Report a bug](https://github.com/mogeldev/SCDA-XBERecomp-android/issues)**

- **Stable release 1.1.0.** Android 10+ (10 experimental), ARM64 or x86_64, Vulkan 1.1.
- Bring your own supported **original-Xbox game**; PC/Xbox 360 versions do not work. No game content included.
- Install the APK, import your game and let the device compile it. [Setup and supported game](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki/Setup).
- **From 1.1.0 on, update over the existing app.** Uninstalling or clearing app data deletes saves/settings.

[Controls](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki/Controls) · [Graphics](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki/Graphics-and-Turnip) · [Compatibility](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki/Compatibility) · [Troubleshooting](https://github.com/mogeldev/SCDA-XBERecomp-android/wiki/Troubleshooting)

## Development & credits

[Build](android/BUILDING.md) · [Tests](android/tests/README.md) · [Port notes](ANDROID_PORT_NOTES.md) · [Release policy](RELEASING.md)

Based on [SCDA-XBERecomp](https://github.com/TGP482/SCDA-XBERecomp) and [XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp) by **TGP482**. Thanks to the upstream contributors; use the upstream project for **PC**.

Project: [MIT](LICENSE). Dependencies: [licenses and notices](android/TOOLCHAIN-NOTICES.md). ISO support uses [extract-xiso](https://github.com/xboxdev/extract-xiso). This product includes software developed by in <in@fishtank.com>.
