# PixelOS 17.2 — OnePlus 10T / Ace Pro (ovaltine)

## 2026-12-30 — 20261230-0852 (Base Release)

### Highlights
- **Android 17 / PixelOS 17.2** with **December 2026 security patch** (`2026-12-05`).
- **Kernel**: Upgraded to Linux **6.6.166-Magic-v1.0**.
- **Built-in Updater**: Added OTA feed overlay (`MagicNeko-NEXT/ota`) and local update support for seamless future incremental delta updates.

### Display & Biometrics
- Calibrated BOE RM692E5 brightness curve and auto-brightness behavior.
- Aligned Always-On Display (AOD) brightness with hardware 10-nit panel output and fixed AOD deep sleep (`SuspendLockout`).
- Improved UDFPS dimming with BOE RM692E5 LUT and reduced lock-screen HBM off flash.
- Adjusted keyguard indication margin and BiometricPrompt layout for QPR2.

### Audio
- Fixed silent earpiece playback for VoIP calls and messenger voice messages (ACDB `MASTER_GAIN` initialized to unity).
- Switched microphone paths to `ADC_NORMAL` with improved gain.
- Synced `tfa98xx-v6` unmute against active speaker chip count.

### System & Hardware
- Unified OTA device assertions for `ovaltine`, `OP5551L1`, and `OP5552L1`, plus per-revision model/marketname properties.
- Switched USB stack to QTI Gadget HAL and enabled OTG (`dr_mode = otg`).
- Enabled QTI PowerHAL launch and scroll boosts.
- Updated WFD/Bluetooth HAL dependencies and blob fixups for Android 17 QPR2.
- Cleaned up benign vendor SELinux denials and removed unused `trusteduilistener` daemon.
- Fixed camera CCI burst writes and removed unused wireless charging thermistor node.
