# WTLWireless MT7902 Custom Build (macOS Tahoe 26.7.3 — Build 25G342)

## Contents
- `Kexts/WTLWireless.kext` — Custom-built `0.15.5` kext bundle (with `Contents/PlugIns/WTLWirelessNative.kext` and `WTLWirelessBt.kext`) compiled for `MT7902` (`0x790214c3`) and macOS Tahoe `25G342` (`xnu-12377.161.15.701.48~2`).
  - Core `WTLWireless` SHA-256: `83a615a22a60fb2d609eb8b6fe8ed2e2b5a2af0e6bfd64bcd4f053e47666e23a`
  - Native `WTLWirelessNative` SHA-256: `b3b2b3056cc2d558d72a50ae89ff1088f8ed88ee101978eb2c791f677ca7f17e`
  - Bluetooth `WTLWirelessBt` SHA-256: `670632a237894214da9de01f4e3e9ccd30395dd3a5e560cd846404e2f3468c23` (keep disabled in `config.plist` when using `SimpleMtkBtFw.kext` + `SimpleMtkBtPatcher.kext`)
- `EFI-Config/config.plist` — Validated OpenCore config (`WTLWireless.kext` enabled, `WTLWirelessNative.kext` enabled for `MinKernel 25.0.0` – `MaxKernel 25.99.99`, `boot-args` includes `-v debug=0x100 keepsyms=1 npci=0x3000 -vi2c-force-polling mtk7902=1 mtkfe=native mtknativeif=1 alcid=13`).
- `WiFi-Tools/` — `mtkwifi` CLI diagnostics/fallback tool and license/notice docs.
- `Source-Customizations/` — Exact patch (`wtlwireless-mt7902-25G342.patch`) against upstream `watchthelight-labs/WTLWireless` `734ca92` (`0.15.5`), generated `abi/25G342/` headers, `firmware/mt7902/` binaries (`SHA256SUMS` matched to `linux-firmware`), and all modified source files.

## Embedded MT7902 Firmware (SHA-256)
- `WIFI_MT7902_patch_mcu_1_1_hdr.bin`: `d73ba9e982f781221a2b9f10c42031f20a9dce046929fc0d55c791a417efe30a`
- `WIFI_RAM_CODE_MT7902_1.bin`: `b5958ac72c71fb8405e080f52d378d02b484812b9f1010c8843727056bbfc998`

## Key Customizations Included
1. `25G342` ABI headers generated from `BootKernelExtensions.kc` and added to `MtkNativeAbi`.
2. Upstream PR #15 Tahoe WCL fix (`kWclReadyDefault = true`, `0x167` / `getHW_ADDR` at slot `511`).
3. Full MT7902 (`0x790214c3`) Connac2 core support ported onto `0.15.5`, including:
   - Connac2 Group 4 offsets (`len >= 40`, `p + 24` / `p + 32`) in `rxTranslated()`.
   - Linux `1a296bfd3e` CLC fix (`if (idx >= 3) continue;`).
   - `MTK_Q_ASPM_OFF` for MT7902 and `setPowerState()` sleep/wake DMA quiesce + PCI/IRQ restore + firmware reload.

## Install to EFI (from macOS)
```zsh
rm -rf /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext
cp -Rp "$HOME/Documents/WTLWireless-MT7902-Tahoe-25G342/Kexts/WTLWireless.kext" /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext
xattr -cr /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext
```
Then reboot and connect via the macOS Wi-Fi menu bar / System Settings -> Wi-Fi.
