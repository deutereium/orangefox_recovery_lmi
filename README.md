# OrangeFox recovery for POCO F2 Pro / Redmi K30 Pro (lmi)

Builds OrangeFox entirely on GitHub Actions (`ubuntu-latest`). Nothing is synced or built locally.

- Source: OrangeFox `fox_12.1` via `https://gitlab.com/OrangeFox/sync.git`
- Device tree: `Sponmer/orangefox_device_xiaomi_lmi` (`fox_12.1`)
- Kernel: E404 `RE404-POCO_F2-R15.zip` from `kvsnr113/e404_kernel_releases` (`LMI-Image`, `LMI-dtb`, `LMI-dtbo.img`) overrides the tree's `prebuilt/`
- Build vars: `FOX_VERSION` removed, `FOX_MAINTAINER_PATCH_VERSION=1`, `OF_DEFAULT_KEYMASTER_VERSION=4.1`, `OF_MAINTAINER=deutereum`
- Avatar: `assets/maintainer.png` (GitHub profile picture of `deutereium`) replaces OrangeFox's About page maintainer image

Run from Actions (`workflow_dispatch`) or push a change to `.github/workflows/build.yml`. The recovery image is uploaded as the `OrangeFox-lmi-<run>` artifact.

Device: A-only, dynamic partitions, SM8250. Decryption is FBE v2 (AOSP 12/13).
