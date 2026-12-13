# Redmi K60 Pro (`socrates`) — HyperOS Gallery & Media Editor for AOSP (Android 17)

Clean, camera-safe **HyperOS Gallery (`4.3.1.15-global`)** + **MiMediaEditor (`2.3.0.9.1-global`)** + patched **`MiuiCore v7.0`** for **Redmi K60 Pro (`socrates` / Snapdragon 8 Gen 2 / Adreno 740)** on Android 17 AOSP ROMs (LineageOS 24, crDroid 17).

## Root Causes Fixed in `MiuiCore_v7.0_Socrates_Fix.zip`
1. **All Cameras Crashing (`SIGSEGV` in `GPUOpenCL::Initialize -> libgsl.so`)**:
   - Upstream `MiuiCore v7.0` injects legacy Xiaomi Mi 9 (Adreno 640) `/vendor/lib64/` OpenCL libs (`libllvm-qcom.so`, `libbccQTI.so`, `librs_adreno_sha1.so`).
   - **Fix:** Stripped all `/vendor` and `system_10`/`system_15` overrides and `camerax-vendor-extensions.jar`.
2. **HyperOS Camera Black Screen (`MCAM_CTARequester` -> `com.miui.securitycenter` not found)**:
   - Upstream `MiuiCore`'s `service.sh` sets `resetprop -n ro.miui.ui.version.code 14`, which tricks HyperOS 3 Camera into thinking it's on stock MIUI/HyperOS and blocking Camera2 until `com.miui.securitycenter` (`SYSTEM_PERMISSION_DECLARE`) runs.
   - **Fix:** Disabled `resetprop -n ro.miui.ui.version.code 14` in `service.sh` and stripped legacy `MiuiBooster.jar` & `miui-framework.jar`, keeping only `micloud-sdk`, `com.miui.core`, `com.miui.system`, and `libmiuinative.so` needed by HyperOS Gallery & MiMediaEditor.

## Installation
1. Flash `MiuiCore_v7.0_Socrates_Fix.zip` in **KernelSU Next / Magisk / APatch** and reboot.
2. Install **HyperOS Gallery (`4.3.1.15-global`)** and **MiMediaEditor (`2.3.0.9.1-global`)**.
3. **HyperOS Camera**, **BSG GCam**, **Stock Camera**, and **HyperOS Gallery** will all work together with zero crashes.

## Related Redmi K60 Pro (`socrates`) Projects
- **HyperOS 3 Camera Port (Android 17 AOSP):** [Redmi-K60-Pro-Hyperos-Camera](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-Hyperos-Camera)
- **Google Camera (BSG MGC 9.6) Max Quality Config:** [Redmi-K60-Pro-GCam-Config](https://github.com/yasin-yildirim-statistics/Redmi-K60-Pro-GCam-Config)
