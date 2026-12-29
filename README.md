# android_kernel_tecno_lh8n (6.12)

Prebuilt Linux 6.12.122 GKI (`SetsunaKernel`) artifacts for TECNO Pova 5 Pro 5G (`LH8n`).

- `prebuilt/dtb.img` & `prebuilt/dtbo.img`: 6.12 LH8n DTB / DTBO
- `modules/vendor_boot/`: 228 first-stage & recovery `.ko` modules
- `modules/vendor/`: 430 vendor `.ko` modules (all aliases dereferenced as real files for `O_NOFOLLOW`)
- `kernel-headers/`: 6.12.122 arm64 UAPI headers
- `Image.gz`: intentionally omitted — drop `Image.gz` at repo root before building
