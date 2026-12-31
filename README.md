<div align="center">

# ASUS TUF Gaming F15 FX506HC Hackintosh

**OpenCore EFI · macOS Tahoe 26.7.3 · Dual boot with Windows**

![macOS](https://img.shields.io/badge/macOS-Tahoe_26.7.3-000000?logo=apple)
![Bootloader](https://img.shields.io/badge/Bootloader-OpenCore-1f6feb)
![CPU](https://img.shields.io/badge/CPU-i5--11400H-0071C5?logo=intel)
![GPU](https://img.shields.io/badge/GPU-RTX_3050-76B900?logo=nvidia)

[Screenshots](#screenshots) · [Status](#status) · [Installation](#post-install) · [Credits](#credits-and-sources)

</div>

> [!WARNING]
> Experimental, shared as-is. Back up your data and your working EFI, and test from a USB drive first.

## Screenshots

<!-- Put your images in the images/ folder using these file names -->
<table>
  <tr>
    <td align="center"><img src="images/about.png" width="400"><br><sub>About This Mac</sub></td>
    <td align="center"><img src="images/graphics.png" width="400"><br><sub>Graphics / Displays</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/desktop.png" width="400"><br><sub>Desktop</sub></td>
    <td align="center"><img src="images/airdrop.png" width="400"><br><sub>AirDrop</sub></td>
  </tr>
</table>

## Hardware

| Component | Detail |
|:--|:--|
| **Laptop** | ASUS TUF Gaming F15 FX506HC |
| **CPU** | Intel Core i5-11400H (Tiger Lake) |
| **iGPU** | Intel UHD Graphics `8086:9A68` |
| **dGPU** | NVIDIA GeForce RTX 3050 Laptop |
| **Wireless** | MediaTek MT7921 (Wi-Fi + Bluetooth) |
| **Ethernet** | Realtek RTL8111 |
| **Storage** | Intel SSD NVMe M.2 512GB |
| **RAM** | DDR4 Dual Channel 16GB |

## Status

| | Feature | Driver / Notes |
|:-:|:--|:--|
| ✅ | **Intel iGPU acceleration** | WhateverXe (GT1 patch), 1536 MB VRAM |
| ✅ | **NVIDIA RTX 3050** | NullMoth |
| ✅ | **Brightness** | SSDT-PNLF |
| ✅ | **Audio** | AppleALC + SimpleHDA, `alcid=56` |
| ✅ | **Wi-Fi** | AirportMtkWlan 2.4.7 |
| ✅ | **Bluetooth** | AirportMtkBtFw + AirportMtkBtPatcher |
| ✅ | **AirDrop** | Both directions |
| ❌ | **Sleep / lid close (S3)** | System does not wake |

## Post-install

Do this after macOS boots successfully with this EFI. **The EFI alone does not give graphics acceleration.**

### Before you start

Copy your whole EFI folder to a USB drive and **confirm you can boot from it**. The included `config.plist` already has:

| Setting | Value |
|:--|:--|
| SMBIOS | `MacBookPro16,2` |
| `csr-active-config` | `430A0000` |
| `SecureBootModel` | `Disabled` |
| `DisableIoMapper` | enabled |
| `AMFIPass.kext` | enabled (taken from the 2001xiaoli repo) |
| `WhateverXe.kext` | enabled |
| `WhateverGreen.kext` | disabled |

<details>
<summary><b>Full boot arguments</b></summary>

```
debug=0x100 keepsyms=1 -amfipassbeta -vi2c-force-polling revpatch=sbvmm nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 gfxrst=4 -lilubetaall -alcbeta alcid=56 shda-lang=en amtk_cc=ID -wex-gt1-fb-only -wex-edp-keep -allow3d -disablegfxfirmware -igfxdvmt -wex-gt1-accel bt_pcie_srs=1 bt-transport-override=0
```

</details>

> [!IMPORTANT]
> `amtk_cc=ID` sets the Wi-Fi country code (`ID` = Indonesia). **Change it to your own region** using the two-letter country code, for example `US`, `JP` or `GB`.

### 1. Intel iGPU: WhateverXe-Graphics 0.4.4

1. These boot arguments are already set:
   ```
   -wex-gt1-fb-only -wex-edp-keep -wex-gt1-accel -allow3d -disablegfxfirmware -igfxdvmt
   ```
2. Download **version 0.4.4** from [WhateverXe-Graphics releases](https://github.com/b00t0x/WhateverXe-Graphics/releases). Do not take the latest version: newer releases have different requirements.
3. Open the `.pkg`. If macOS blocks it, allow it under **System Settings → Privacy & Security**.
4. Restart once the installer reports success. If it reports an error, fix it before restarting.
5. Verify: **System Information → Graphics** should show the Intel GPU with 1536 MB.

### 2. NVIDIA RTX 3050: NullMoth driver

1. Download the latest `1401-Mac-<version>.dmg` from [releases](https://github.com/nullmoth/nvidia-macos-driver/releases).
2. Keep the disk that holds your OpenCore plugged in, then open the `.dmg` and run **1401**.
3. Follow the steps. **Review the changes it shows** before accepting them.
4. Restart, allow the extensions under **System Settings → Privacy & Security** if asked, then restart again.
5. Verify under **System Information → Graphics/Displays** that the RTX 3050 reports Metal support.

> [!NOTE]
> The internal panel is driven by the Intel iGPU. This config keeps `MacBookPro16,2`, does not block `IONDRVSupport`, and leaves GPU BAR resizing off. If the app proposes changing these, do not accept.

### If something breaks

Boot from your backup USB. For NVIDIA, pick **1401: Remove NVIDIA driver** in the OpenCore menu. For Intel graphics, run `uninstall.sh` as guided in the [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics) repo.

### Disable sleep

```
sudo pmset -a sleep 0 disablesleep 1
```

## Audio

macOS Tahoe no longer ships `AppleHDA`, so [SimpleHDA](https://github.com/laobamac/SimpleHDA) is used together with AppleALC.

- Load order: `Lilu` → `AppleALC` → `SimpleHDA` (`MinKernel 25.0.0`)
- Boot argument: `alcid=56`

> [!NOTE]
> **No sound? Don't panic.** As noted in the [2001xiaoli repo](https://github.com/2001xiaoli/Asus-FX506HEB_i5-11400H_Hackintosh), force restart the laptop with the power button. After it boots again, audio should work. Save your work first if the system is still running.

## Wi-Fi, Bluetooth and AirDrop

Uses the Tahoe build of [AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) 2.4.7:

- `AirportMtkWlan.kext`, `AirportMtkBtFw.kext`, `AirportMtkBtPatcher.kext`
- `BlueToolFixup.kext` is **disabled**
- Boot arguments `bt_pcie_srs=1 bt-transport-override=0`
- `DisableIoMapper` enabled
- Boot argument `amtk_cc=ID` (change to your country code)
- NVRAM `bluetoothInternalControllerInfo` and `bluetoothExternalDongleFailed` under both `Add` and `Delete`

## Kexts and ACPI

| Purpose | Kexts |
|:--|:--|
| Core | Lilu, VirtualSMC, RestrictEvents, AMFIPass |
| Graphics | WhateverXe, NMTrust |
| Audio | AppleALC, SimpleHDA |
| Wi-Fi / Bluetooth | AirportMtkWlan, AirportMtkBtFw, AirportMtkBtPatcher |
| Keyboard / touchpad | VoodooPS2Controller, VoodooI2C, VoodooI2CHID, BrightnessKeys |
| Sensors / battery | SMCBatteryManager, SMCLightSensor, SMCProcessor, SMCSuperIO |
| Other | RealtekRTL8111, NVMeFix, CpuTscSync, USBToolBox, UTBDefault, XHCI-unsupported, RogControl |

**ACPI:** SSDT-EC, MCHC, PLUG, PNLF, RTCAWAC, SBUS, TPD0-TEST, USB-Reset, USBX, XOSI, FX506HC

## Before you use this EFI

Generate your own `PlatformInfo > Generic` values (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS). They are placeholders in this repository.

Some boot arguments (such as `amfi_get_out_of_my_way=0x1`) lower macOS security.

## Credits and sources

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, AppleALC, VirtualSMC, BlueToolFixup and other kexts
- [2001xiaoli](https://github.com/2001xiaoli/Asus-FX506HEB_i5-11400H_Hackintosh): FX506HEB EFI, GT1-patched WhateverXe, SSDT-PNLF, AMFIPass
- [Nanigummadi](https://github.com/Nanigummadi/ASUS-TUF-F15-FX506HC-Hackintosh-Mac-OS): FX506HC EFI used as a reference
- [Arxusion](https://github.com/Arxusion/AirportMtkWlan): MediaTek Wi-Fi and Bluetooth kexts
- [laobamac](https://github.com/laobamac/SimpleHDA): SimpleHDA
- [5T33Z0](https://github.com/5T33Z0/OCLP4Hackintosh): Tahoe audio guide
- [Dortania](https://github.com/dortania): guides and OCLP
- [ic005k](https://github.com/ic005k/OCAuxiliaryTools): OCAuxiliaryTools
- [b00t0x](https://github.com/b00t0x/WhateverXe): WhateverXe and [WhateverXe-Graphics](https://github.com/b00t0x/WhateverXe-Graphics)
- [NullMoth](https://github.com/nullmoth/nvidia-macos-driver): NVIDIA driver
- The authors of AMFIPass and all other kexts

All kexts and tools belong to their respective authors and keep their own licenses.
