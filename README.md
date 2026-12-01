# OBS Studio — Windows Portable

![version](https://img.shields.io/badge/version-v33.0.3-blue?style=flat-square) ![platform](https://img.shields.io/badge/platform-Windows_10_%7C_11-0078D6?style=flat-square) ![license](https://img.shields.io/badge/license-GPL-2.0-green?style=flat-square) ![status](https://img.shields.io/badge/status-unofficial-orange?style=flat-square)

> **Unofficial package.** Not affiliated with the OBS Studio maintainers. Upstream project: [obsproject/obs-studio](https://github.com/obsproject/obs-studio).

**Version:** `33.0.3` · **Platform:** Windows x64

**OBS Studio** is the standard for live streaming and local recording: scene composition, sources, filters, audio routing and a large plugin API.

This repository republishes the **Windows** packages of **33.0.3** (x64 and ARM64) as both a portable ZIP and an installer, with clear file names for direct download.

## Download

| Asset | Type | Architecture | Notes |
|---|---|---|---|
| `OBS-Studio-33.0.3-portable-x64.zip` | Portable ZIP | x64 | No installation, no admin rights |
| `OBS-Studio-33.0.3-setup-x64.exe` | Installer EXE | x64 | Per-user install, Start menu entry |
| `OBS-Studio-33.0.3-portable-arm64.zip` | Variant | — | portable, Windows on ARM |

## Requirements

- Windows 10 21H2+ or Windows 11
- DirectX 11 capable GPU
- 8 GB RAM
- 2 GB free disk per recording hour at 1080p60

## Portable: how to run

1. Download and extract the ZIP for your architecture to a fast disk, e.g. `D:\OBS`.
2. Run `bin\64bit\obs64.exe`.
3. Profiles, scenes and plugins stay inside the extracted folder — copy the whole tree to move setups.
4. Add plugins into `obs-plugins\64bit` and their data into `data\obs-plugins`.

## Installer: how to install

1. Download the installer, run it, accept SmartScreen.
2. Install, launch, and run the auto-configuration wizard.
3. Add plugins via the official installer versions where available.

## Notes and gotchas

- Portable mode stores everything locally — good for USB use, but back it up.
- OBS 33 requires a DX11 GPU; very old Intel iGPUs fall back to software rendering with low FPS.
- Auto-update is disabled in portable mode by design.

## SmartScreen / antivirus

These packages are unsigned, so Windows may show *"Windows protected your PC"* on first run. Click **More info → Run anyway**. If your antivirus flags a file, temporarily exclude the folder and check that you downloaded it from this repository's releases page.

## Versioning

Release tags match the upstream version they correspond to. A newer upstream release gets a new tag here; nothing else changes.

## License and trademarks

GPL-2.0 — full text in [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md).

All product names and logos belong to their owners. This repository only redistributes unmodified binaries of [obsproject/obs-studio](https://github.com/obsproject/obs-studio) under its license.

## Related

- Upstream repository: https://github.com/obsproject/obs-studio
- Official website: https://obsproject.com

---

<sub>Mirror maintained for convenience. Found a bug that also exists upstream? Report it there — but mention this repository so it can be reproduced.</sub>
