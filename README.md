# Redmi Note 13 5G/13R Pro/POCO X6 Neo 5G (gold/iron) Local Manifest

Local manifest for building RisingOS Revived (Android 17) for the Redmi Note 13 5G/13R Pro/POCO X6 Neo 5G (`gold`/`iron`), and how to build it.

Releases, and what works on them, are in [risingos-gold](https://github.com/xiaomi-gold-iron/risingos-gold).

## What gold.xml adds

| Path | Repository |
| --- | --- |
| `device/xiaomi/gold` | the [device tree](https://github.com/xiaomi-gold-iron/android_device_xiaomi_gold/tree/seventeen) |
| `vendor/xiaomi/gold` | the [proprietary files](https://github.com/xiaomi-gold-iron/android_vendor_xiaomi_gold/tree/seventeen) |
| `device/xiaomi/gold-kernel` | the kernel, prebuilt: the `release` branch of [android_kernel_xiaomi_gold](https://github.com/Star-caorui/android_kernel_xiaomi_gold/tree/release) (always tracks the latest release tag) |
| `device/mediatek/sepolicy_vndr`, `hardware/mediatek`, `hardware/xiaomi` | LineageOS |

## Patches

`gold.xml` replaces none of RisingOS's core projects. The build adjusts a few synced projects using the device tree's [platform patches](https://github.com/xiaomi-gold-iron/android_device_xiaomi_gold/tree/seventeen#platform-patches), which `device/xiaomi/gold/patches/apply.sh lineage` applies after every `repo sync`.

## Building

You need `repo` and `git-lfs`, plus the usual [Android / LineageOS build dependencies](https://wiki.lineageos.org/devices/).

```sh
# Initialize RisingOS Revived (seventeen) source tree
repo init -u https://github.com/RisingOS-Revived/android -b seventeen --git-lfs

# Add local manifests
git clone -b seventeen https://github.com/xiaomi-gold-iron/local_manifests .repo/local_manifests

# Sync sources
repo sync -c --no-clone-bundle --optimized-fetch --prune --force-sync -j$(nproc --all)

# Apply required platform patches
device/xiaomi/gold/patches/apply.sh lineage

# Set up build environment
source build/envsetup.sh

# Clone private signing keys (or generate your own with `gk -s`)
git clone -b seventeen https://github.com/ayusc/android_vendor_lineage-priv_keys vendor/lineage-priv/keys

# Build recovery rom
riseup gold user
rise b

# Build fastboot rom
riseup gold user
rise fb
```

To build a fastboot update package instead, run `rise fb` after `riseup gold userdebug` (or `rise sb` for a signed OTA package). The output is in `out/target/product/gold/`.

## The kernel

The build takes the kernel prebuilt from `device/xiaomi/gold-kernel`: android_kernel_xiaomi_gold's Release workflow
builds it with [android_kernel_xiaomi_gold_manifest](https://github.com/Star-caorui/android_kernel_xiaomi_gold_manifest/tree/lineage-24.0#readme)
and commits it to its `release` branch, tagging each build, laid out as LineageOS's `build_kernel` lays it out. `gold.xml` tracks
`revision="release"` so `repo sync` always pulls the latest kernel release tag automatically. To build the kernel from source instead, follow that manifest's README
and point the device tree's `TARGET_KERNEL_DIR` at its output.

## Where the kernel and the proprietary files come from

The kernel image, its certified boot image and the GKI modules are Google's builds. The vendor modules, the device tree blob and its overlay are built from source; [`verify/`](https://github.com/Star-caorui/android_kernel_xiaomi_gold/tree/OS3.0.5.0.VNQMIXM/verify) on android_kernel_xiaomi_gold's `OS3.0.5.0.VNQMIXM` branch shows they give stock's modules, DTB and DTBO. The proprietary files are from Xiaomi's stock package; which one, how to check the files against it and how to make them yourself is in the README of [android_vendor_xiaomi_gold](https://github.com/xiaomi-gold-iron/android_vendor_xiaomi_gold/tree/seventeen#readme).
