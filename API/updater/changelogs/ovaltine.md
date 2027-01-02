# PixelOS 17.2 — OnePlus 10T / Ace Pro (ovaltine)

## 2027-01-02 — 20270102-0759

### Display & Biometrics
- Synced BOE RM692E5 (120/90/60 Hz) OFP panel timings and DSI commands from OOS 16:
  - Added DBV reset (`51 00 00`) after exiting AOD (`0x38`) to prevent max-brightness flash on unlock/AOD exit.
  - Added `oplus,ofp-backlight-on-period = <2>` to match the panel's 2-frame normal backlight latch on HBM exit.
  - Dropped the `0x40` batch flag and added per-mode 1-frame post-delay (`9/12/17 ms`) in `hbm-on`.
- Guarded `oplus_ofp_aod_off_handle()` against `power_mode_early == SDE_MODE_DPMS_OFF` to stop stale backlight restore right before screen-off.
- Restored PWM drive profile via `oplus_hbm_pwm_state(panel, false)` when HBM clears on `SDE_MODE_DPMS_OFF` or `bl_level == 0`.
- Restricted `oplus_ssc_interact` secondary panel notifier retries to foldable devices only.

### Stability & Thermals
- Enabled CNSS2 WLAN subsystem self-recovery (`qcom,cnss-enable-self-recovery` DT check + `post-fs-data` sysfs write) to prevent full SoC panic reboots on Wi-Fi firmware crashes.
- Forked QTI thermal HAL into `device/oneplus/sm8450-common` with calibrated SM8475 (`cape`) skin thresholds to reduce premature thermal throttling and UI stutters.
- Dropped bring-up `clk_ignore_unused` and `pd_ignore_unused` kernel cmdline flags on Linux 6.6.

### Camera
- Patched `CamX::NCSService::UnregisterService` in `camera.qcom.so` to unlock and return cleanly on out-of-range slot indices instead of aborting.
- Removed premature sensor power-down in `VIDIOC_CAM_SENSOR_STOP` to avoid double power-down, MCLK warnings, and CCI refcount errors.

### Incremental OTA
- Added multi-base delta packages from `20261230-0752` (12.1 MB) and `20261230-0852` (5.0 MB).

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
