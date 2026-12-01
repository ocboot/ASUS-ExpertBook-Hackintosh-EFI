# ASUS ExpertBook — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS ExpertBook** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS ExpertBook B9450FA** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ExpertBook-Hackintosh-EFI/releases/download/latest/ASUS-ExpertBook-B9450FA-EFI.7z) · [Details](https://ocboot.com/asus-expertbook-b9450fa-efi/) |
| **ASUS ExpertBook P2451FB** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ExpertBook-Hackintosh-EFI/releases/download/latest/ASUS-ExpertBook-P2451FB-EFI.7z) · [Details](https://ocboot.com/asus-expertbook-p2451fb-efi/) |

## Model Notes & BIOS Settings

### ASUS ExpertBook P2451FB

BIOS setup is straightforward—simply disable Secure Boot.

iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, webcam, and CPU power management all work; external display output is untested. USB ports are mapped for the standard layout; if any individual port is not recognized, you can fine-tune the USB port mapping to match your physical ports.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-ExpertBook-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
