# WTLWireless MT7902 Custom Build (macOS Tahoe 26.7.3 — Build 25G342)

> [!NOTE]
> **Project Status:** This project is no longer actively developed as I have upgraded to an Intel AX200. The repository remains accessible, and anyone is free to use the code, patches, or prebuilt kexts.

## Contents
- `Kexts/WTLWireless.kext` — Custom-built `0.15.5` kext bundle (with `Contents/PlugIns/WTLWirelessNative.kext` and `WTLWirelessBt.kext`) compiled for `MT7902` (`0x790214c3`) and macOS Tahoe `25G342` (`xnu-12377.161.15.701.48~2`).
  - Core `WTLWireless` SHA-256: `83a615a22a60fb2d609eb8b6fe8ed2e2b5a2af0e6bfd64bcd4f053e47666e23a`
  - Native `WTLWirelessNative` SHA-256: `b3b2b3056cc2d558d72a50ae89ff1088f8ed88ee101978eb2c791f677ca7f17e`
  - Bluetooth `WTLWirelessBt` SHA-256: `670632a237894214da9de01f4e3e9ccd30395dd3a5e560cd846404e2f3468c23` (keep disabled in `config.plist` when using `SimpleMtkBtFw.kext` + `SimpleMtkBtPatcher.kext`)
- `EFI-Config/config.plist` — Validated OpenCore config (`WTLWireless.kext` enabled, `WTLWirelessNative.kext` enabled for `MinKernel 25.0.0` – `MaxKernel 25.99.99`, `boot-args` includes `-v debug=0x100 keepsyms=1 npci=0x3000 -vi2c-force-polling mtk7902=1 mtkfe=native mtknativeif=1 alcid=13`).
- `WiFi-Tools/` — `mtkwifi` CLI diagnostics/fallback tool and license/notice docs.
- `Source-Customizations/` — Patches (`wtlwireless-mt7902-25G342.patch`, `mt7902-5ghz-wpa3-6ghz.patch`) against upstream `watchthelight-labs/WTLWireless` `734ca92` (`0.15.5`), generated `abi/25G342/` headers, `firmware/mt7902/` binaries (`SHA256SUMS` matched to `linux-firmware`), and all modified source files.

## Embedded MT7902 Firmware (SHA-256)
- `WIFI_MT7902_patch_mcu_1_1_hdr.bin`: `d73ba9e982f781221a2b9f10c42031f20a9dce046929fc0d55c791a417efe30a`
- `WIFI_RAM_CODE_MT7902_1.bin`: `b5958ac72c71fb8405e080f52d378d02b484812b9f1010c8843727056bbfc998`

## Hardware Capabilities & Limitations
![Wi-Fi 5GHz Working](wifi.png)

- **2.4 GHz & 5 GHz (802.11n / 802.11ac)**: Supported — **5 GHz connection is now stable under 802.11ac** (1x1 1SS, up to 80 MHz channel bandwidth).
- **802.11ax (Wi-Fi 6) & WPA3**: **Limitation — Cannot connect** to 802.11ax (Wi-Fi 6) or WPA3 networks yet (even if you set an 802.11ax router to 802.11ac mode, it still does not work). Use a native 802.11ac (or 802.11n) router with WPA2-PSK.
- **6 GHz (Wi-Fi 6E)**: **Not supported on macOS Tahoe**.

## Key Customizations Included
1. `25G342` ABI headers generated from `BootKernelExtensions.kc` and added to `MtkNativeAbi`.
2. Upstream PR #15 Tahoe WCL fix (`kWclReadyDefault = true`, `0x167` / `getHW_ADDR` at slot `511`).
3. Full MT7902 (`0x790214c3`) Connac2 core support ported onto `0.15.5`, including:
   - Connac2 Group 4 offsets (`len >= 40`, `p + 24` / `p + 32`) in `rxTranslated()`.
   - Linux `1a296bfd3e` CLC fix (`if (idx >= 3) continue;`).
   - `MTK_Q_ASPM_OFF` for MT7902 and `setPowerState()` sleep/wake DMA quiesce + PCI/IRQ restore + firmware reload.
4. **5 GHz & 802.11ax stability + WPA3/PMF fixes (`mt7902-5ghz-wpa3-6ghz.patch`)**:
   - Fixed `WTBL_VHT` enable bit (`wvht[5] = 1`), 1SS `STA_REC_VHT` MCS mask (`0xfffc` for `nicNss == 1`), and disabled invalid 1SS `TX STBC` in `assocIes()`.
   - Re-applied `chanSwitch()` and `macSetTiming()` after `roc(false)` so 5 GHz 40/80 MHz channel width is preserved after Remain-On-Channel abort.
   - Removed erroneous `MT_TXD2_HTC_VLD` on Connac2 management frames in `txQueue()`.
   - Added 802.11ax (HE) capability/operation parsing, HE association IE, and Connac2 `STA_REC_HE_BASIC` (`0x16`).
   - Added PMF (`MFPC`/`MFPR`), WPA3-SAE (`AKM 8`), PSK-SHA256 (`AKM 6`), and OWE (`AKM 18`) support in `bssJoinable()`, `assocIes()`, `getCARD_CAPABILITIES()`, and `setWCL_ASSOCIATE()`.

## Credits & References
- **Upstream `WTLWireless`**: [watchthelight-labs/WTLWireless](https://github.com/watchthelight-labs/WTLWireless) (`734ca92` / `0.15.5`, ISC & Clear BSD).
- **Linux `mt76` / `mt7921` / `mt7925` & `linux-firmware`**: MediaTek Inc. & Felix Fietkau (Connac2 WFDMA, register maps, CLC/SKU power tables, and `mt7902` firmware blobs).
- **MT7902 macOS Tahoe `25G342` Port & Fixes**: Custom Connac2 porting, `25G342` `kcabi` generation, 5 GHz VHT/ROC fixes, 802.11ax HE support, and WPA3/OWE integration.

## Install to EFI (from macOS)
```zsh
rm -rf /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext
cp -Rp "$HOME/Documents/WTLWireless-MT7902-Tahoe-25G342/Kexts/WTLWireless.kext" /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext
xattr -cr /Volumes/EFI_BOOT/EFI/OC/Kexts/WTLWireless.kext