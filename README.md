# android_kernel_tecno_lh8n (6.18)

Prebuilt Linux 6.18.70 GKI (`SetsunaKernel`) artifacts for TECNO Pova 5 Pro 5G (`LH8n`).

- `prebuilt/dtb.img` & `prebuilt/dtbo.img`: 6.18 LH8n DTB / DTBO
- `modules/vendor_boot/`: 228 first-stage & recovery `.ko` modules
- `modules/vendor/`: 407 vendor `.ko` modules (all aliases dereferenced as real files for `O_NOFOLLOW`)
- `kernel-headers/`: 6.18.70 arm64 UAPI headers
- `Image.gz`: intentionally omitted — drop unrooted 6.18 `Image.gz` at repo root before building
