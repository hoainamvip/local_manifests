# local_manifests

Local manifest for building **PixelOS** (Android 17 QPR2, Kernel 6.6) for the **Xiaomi 12S Pro (`unicorn`)**.

## What's inside

`unicorn_6.6.xml` syncs:

- **Kernel 6.6:** kernel (with built-in TIPC & SUSFS v2.4.0), devicetrees, modules, and build (`hoainamvip`, branch `lineage-24.0-6.6`)
- **KernelSU-Next:** integrated in kernel tree (branch `dev-susfs`)
- **Device / vendor:** `sm8450-common` and `unicorn` (`hoainamvip`, branch `lineage-24.0-6.6`)
- **Hardware/xiaomi:** (`hoainamvip`, branch `lineage-24.0`)
- **QCOM CAF 6.6 HALs:** `audio/pal` (`cnb-q2-caf-sm8450-6.6`), `audio/primary-hal` (`lineage-24.0-6.6`), and `display/hal` (`lineage-24.0-caf-sm8450-6.6`) (`hoainamvip`)
- **Hardware/dolby:** AIDL Dolby Atmos with stock `unicorn` tuning (`hoainamvip`, branch `cnb-q2`)
- **MiuiCamera:** device and vendor with Git LFS (`hoainamvip`, branch `lineage-24.0`)

## Usage

Run all commands from the root of your PixelOS source directory, synced from the [PixelOS manifest](https://github.com/PixelOS-AOSP/android_manifest) (branch `seventeen-qpr2`).

**1. Initialize the PixelOS source (skip if already done)**
```bash
repo init -u [https://github.com/PixelOS-AOSP/android_manifest.git](https://github.com/PixelOS-AOSP/android_manifest.git) -b seventeen-qpr2 --git-lfs
```

**2. Clone this repo as your local manifests**
```bash
rm -rf .repo/local_manifests
git clone -b unicorn-6.6 [https://github.com/hoainamvip/local_manifests.git](https://github.com/hoainamvip/local_manifests.git) .repo/local_manifests
```

**3. Sync the source**
```bash
repo sync -c --no-tags --no-clone-bundle --force-sync -j$(nproc --all)
```

**4. Update KernelSU-Next version fallback (required for Kleaf sandbox)**
```bash
KSU_DIR="kernel/platform/kernel-6.6/vendor/xiaomi/sm8450-kernel/KernelSU-Next"
REMOTE=$(git -C "$KSU_DIR" remote | head -n 1)
git -C "$KSU_DIR" fetch --unshallow --tags "$REMOTE" dev-susfs 2>/dev/null || \
  git -C "$KSU_DIR" fetch --tags "$REMOTE" dev-susfs
KSU_VER=$((30000 + $(git -C "$KSU_DIR" rev-list --count HEAD)))
KSU_TAG=$(git -C "$KSU_DIR" describe --tags --abbrev=0)
sed -i "s/^KSU_VERSION_FALLBACK :=.*/KSU_VERSION_FALLBACK := $KSU_VER/; s/^KSU_VERSION_TAG_FALLBACK :=.*/KSU_VERSION_TAG_FALLBACK := $KSU_TAG/" "$KSU_DIR/kernel/Kbuild"
```

**5. Set up the build environment and pick the device**
```bash
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
source build/envsetup.sh
breakfast unicorn user
```

**6. Build**
```bash
m pixelos -j$(nproc --all)
```

> **Note:** `custom_unicorn.mk` includes `-include vendor/lineage-priv/keys/keys.mk`. Place your signing keys in `vendor/lineage-priv/keys` before building if you want signed `release-keys` builds.

## Credits

- [PixelOS-AOSP](https://github.com/PixelOS-AOSP)
- [cupid-development](https://github.com/cupid-development)
- [LineageOS](https://github.com/LineageOS)
- [Evolution-X](https://github.com/Evolution-X) / [Evolution-X-Devices](https://github.com/Evolution-X-Devices)
- [TheMuppets](https://github.com/TheMuppets)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) & SUSFS