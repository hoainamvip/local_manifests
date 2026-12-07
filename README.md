# local_manifests

Local manifest for building **PixelOS** (Android 17) for the **Xiaomi 12S Pro (`unicorn`)** with Kernel 5.10, KernelSU-Next + SuSFS, Dolby Atmos, and MIUI Camera.

## What's inside

`unicorn.xml` syncs all repositories from personal forks (`hoainamvip`):

- **Kernel 5.10:** `sm8450`, `sm8450-devicetrees`, `sm8450-modules` (branch `lineage-24.0`)
- **KernelSU-Next + SuSFS:** `KernelSU-Next` (branch `unicorn-5.10-susfs`)
- **Device & Vendor:** `unicorn` and `sm8450-common` (branch `lineage-24.0`)
- **Hardware:** `hardware/xiaomi` and `hardware/dolby` (branch `lineage-24.0`)
- **MIUI Camera:** `device` and `vendor` for `unicorn` (branch `lineage-24.0`, uses Git LFS)

## Usage

Run everything from the root of your PixelOS source directory:

```bash
# Clone local_manifests
git clone -b pixelos-a17 [https://github.com/hoainamvip/local_manifests.git](https://github.com/hoainamvip/local_manifests.git) .repo/local_manifests

# Sync source
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)
