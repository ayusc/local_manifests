# local_manifests

The local manifest for building RisingOS Revived (Android 17) for the Redmi Note 13 5G (`gold`), and how to build it.

Releases, and what works on them, are in [risingos-gold](https://github.com/ayusc/risingos-gold).

## What gold.xml adds

| Path | Repository |
| --- | --- |
| `device/xiaomi/gold` | the [device tree](https://github.com/ayusc/android_device_xiaomi_gold/tree/seventeen) |
| `vendor/xiaomi/gold` | the [proprietary files](https://github.com/ayusc/android_vendor_xiaomi_gold/tree/seventeen) |
| `device/xiaomi/gold-kernel` | the kernel, prebuilt: the `release` branch of [android_kernel_xiaomi_gold](https://github.com/Star-caorui/android_kernel_xiaomi_gold/tree/release) (always tracks the latest release tag) |
| `device/mediatek/sepolicy_vndr`, `hardware/mediatek`, `hardware/xiaomi` | LineageOS |

## Patches

`gold.xml` replaces none of LineageOS's projects. The build changes a few of them with the device tree's [platform patches](https://github.com/ayusc/android_device_xiaomi_gold/tree/seventeen#platform-patches), which `device/xiaomi/gold/patches/apply.sh lineage` commits after every `repo sync`, as below.

## Building

You need `repo` and `git-lfs`, plus the usual [LineageOS build dependencies](https://wiki.lineageos.org/devices/).

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
git clone -b seventeen https://github.com/ayusc/local_manifests .repo/local_manifests
repo sync -c
device/xiaomi/gold/patches/apply.sh lineage

source build/envsetup.sh
breakfast gold userdebug
m bacon
```

The output is in `out/target/product/gold/`.

## The kernel

The build takes the kernel prebuilt from `device/xiaomi/gold-kernel`: android_kernel_xiaomi_gold's Release workflow
builds it with [android_kernel_xiaomi_gold_manifest](https://github.com/Star-caorui/android_kernel_xiaomi_gold_manifest/tree/lineage-24.0#readme)
and commits it to its `release` branch, tagging each build, laid out as LineageOS's `build_kernel` lays it out. `gold.xml` tracks
`revision="release"` so `repo sync` always pulls the latest kernel release tag automatically. To build the kernel from source instead, follow that manifest's README
and point the device tree's `TARGET_KERNEL_DIR` at its output.

## Where the kernel and the proprietary files come from

The kernel image, its certified boot image and the GKI modules are Google's builds. The vendor modules, the device tree blob and its overlay are built from source; [`verify/`](https://github.com/Star-caorui/android_kernel_xiaomi_gold/tree/OS3.0.5.0.VNQMIXM/verify) on android_kernel_xiaomi_gold's `OS3.0.5.0.VNQMIXM` branch shows they give stock's modules, DTB and DTBO. The proprietary files are from Xiaomi's stock package; which one, how to check the files against it and how to make them yourself is in the README of [android_vendor_xiaomi_gold](https://github.com/ayusc/android_vendor_xiaomi_gold/tree/seventeen#readme).
