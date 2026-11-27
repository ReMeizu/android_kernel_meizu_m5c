# Linux kernel for the Meizu M5c — OpenHarmony / Oniro

Linux 4.9 kernel for the Meizu M5c (MediaTek MT6737M), targeting OpenHarmony
(Oniro `hybris_generic`) with an Android HAL container.

Based on the `lineage-20.0` branch with the kernel changes required by
OpenHarmony:

- OpenHarmony `access_token_id` driver (`/dev/access_token_id`) and additive
  binder sender-info ioctls (`BINDER_FEATURE_SET`, `BINDER_GET_ACCESS_TOKEN`,
  `BINDER_GET_SENDER_INFO`).
- `PID_NS`, `UTS_NS`, `DEVTMPFS`, static `android-binder` device and ext4
  POSIX ACLs enabled in `m5c_defconfig`.
- Mali r7p0 imported dma-buf map-on-import by default to avoid render_service
  translation faults.

## Building

Use the AOSP GCC 4.9 toolchain (`aarch64-linux-android-4.9`).

```sh
make O="$PWD/out" ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- \
    DRVGEN_FILE_LIST= TARGET_BUILD_VARIANT= m5c_defconfig
make O="$PWD/out" ARCH=arm64 CROSS_COMPILE=aarch64-linux-android- \
    DRVGEN_FILE_LIST= TARGET_BUILD_VARIANT= -j"$(nproc)" Image.gz-dtb
```

`m5c_defconfig` appends the stock board device tree
(`arch/arm64/boot/dts/mediatek/m5c-stock.dts`) to produce `Image.gz-dtb`.

## License

Licensed under the GPL version 2; see [COPYING](COPYING).
