# Redmi K60 Pro (socrates) — HyperOS Gallery & Media Editor for AOSP (Android 17)

Clean, camera-safe **HyperOS Gallery (4.3.1.15-global)** + **MiMediaEditor (2.3.0.9.1-global)** setup for **Redmi K60 Pro (socrates / Snapdragon 8 Gen 2 / Adreno 740)** on Android 17 AOSP ROMs (LineageOS 24, crDroid 17).

## Why Standard MiuiCore Breaks Cameras on socrates
Upstream MiuiCore v7.0 (ported from Xiaomi Mi 9 / Adreno 640) injects legacy /vendor/lib64/ OpenCL libraries:
- libllvm-qcom.so
- libbccQTI.so
- librs_adreno_sha1.so

On Snapdragon 8 Gen 2 (kalama / Adreno 740), overriding those /vendor/lib64/ libraries causes GPUOpenCL::Initialize() -> libCB.so -> libgsl.so (SIGSEGV) in camera.qcom.so, crashing **every camera app** on the device.

## Fix
Removing /vendor (system/vendor and endor) and camerax-vendor-extensions.jar from MiuiCore keeps micloud-sdk + com.miui.core + com.miui.system 100% functional for **HyperOS Gallery** & **MiMediaEditor** while leaving Snapdragon 8 Gen 2's native Adreno 740 GPU/OpenCL stack untouched.
