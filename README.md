# HUAWEI Laptop AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HUAWEI Laptop AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HUAWEI MateBook 13 14 & HONOR MagicBook 14 15 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/HUAWEI-Laptop-AMD-Hackintosh-EFI/releases/download/latest/HUAWEI-MateBook-13-14-HONOR-MagicBook-14-15-Ryzen-EFI.7z) · [Details](https://ocboot.com/huawei-matebook-honor-magicbook-amd-efi/) |
| **HUAWEI MateBook D 14 15 & HONOR MagicBook 2019 Pro 16 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/HUAWEI-Laptop-AMD-Hackintosh-EFI/releases/download/latest/HUAWEI-MateBook-D-14-15-HONOR-MagicBook-2019-Pro-16-Ryzen-EFI.7z) · [Details](https://ocboot.com/huawei-matebook-d-honor-magicbook-pro-amd-efi/) |
| **HUAWEI MateBook D 16 CREM-WXX9** | - | - | macOS | [Download 7z](https://github.com/ocboot/HUAWEI-Laptop-AMD-Hackintosh-EFI/releases/download/latest/HUAWEI-MateBook-D-16-CREM-WXX9-EFI.7z) · [Details](https://ocboot.com/huawei-matebook-d-16-crem-wxx9-efi/) |

## Model Notes & BIOS Settings

### HUAWEI MateBook 13 14 & HONOR MagicBook 14 15 Ryzen

This model is difficult to install and is not recommended for beginners.

BIOS version 1.20—please make sure to use this BIOS version for installation.

Do not replace the wireless card with a native/OOB Broadcom card; Wi-Fi will not turn on.

Still no iGPU hardware acceleration; please disable hardware acceleration in Chrome and Firefox.

Webcam and microphone do not work.

External display works.

Trackpad does not work well; using a mouse is recommended.

No iGPU hardware acceleration, though 4K playback is effortless.

Disable Secure Boot in BIOS.

Update to the latest BIOS version if possible.

Some users reported that after replacing the card with a native/OOB Broadcom wireless card, Wi-Fi cannot be turned on.

Trackpad works.

Compatible:
- MagicBook 14 2020 NBLL-WXX9
- MagicBook 14 2021 NMH-WXX9
- MagicBook 15 2021 BMH-WDX9
- MagicBook Pro 16 2020 HLYL-WXX9
- MateBook 13 2020 2021 HNL-WXX9
- MateBook 14 2020 KLVL-WXX9

### HUAWEI MateBook D 14 15 & HONOR MagicBook 2019 Pro 16 Ryzen

In BIOS, you only need to disable Secure Boot.

The iGPU still does not support hardware acceleration.

For 4-core processors, Ventura is the recommended maximum; Sonoma may experience stuttering.

Secure Boot must be disabled in BIOS.

This bootloader is for the Huawei HONOR MagicBook Pro 16.2 AMD laptop.

BIOS version 1.09—please make sure to use this BIOS version for installation.

There are no other settings to adjust in BIOS; just disable Secure Boot and change the boot order.

Do not replace the wireless card with a native/OOB Broadcom card; Wi-Fi will not turn on.

Still no iGPU hardware acceleration; please disable hardware acceleration in Chrome and Firefox.

Microphone does not work.

AppleALC can drive the audio codec, but the volume is too low; use VoodooHDA instead, which at least gives normal volume levels.

Supports the 4-core processor variant of this model.

The bootloader has been optimized and can theoretically install Sonoma or macOS 15.

Compatible:
- MagicBook 2019(KPRC-WX0)
- MateBook D 15 2020(BOHK-WAX9X)
- MagicBook Pro 16 2019(HLY-WX9XX)
- MateBook D 14 2018(KPL-W0X)
- MateBook D 14 2020(NBLK-WAX9X)

### HUAWEI MateBook D 16 CREM-WXX9

In the BIOS, you only need to disable Secure Boot.

The trackpad does not work well; using a mouse is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HUAWEI-Laptop-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
