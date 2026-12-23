# OrangeFox recovery for POCO F2 Pro / Redmi K30 Pro (lmi)

Builds OrangeFox entirely on GitHub Actions (`ubuntu-latest`). Nothing is synced or built locally.

- Source: OrangeFox `fox_12.1` via `https://gitlab.com/OrangeFox/sync.git`
- Device tree: `Sponmer/orangefox_device_xiaomi_lmi` (`fox_12.1`)
- Kernel: prebuilt, bundled in the device tree
- Build vars: `FOX_VERSION` removed, `FOX_MAINTAINER_PATCH_VERSION=1`, `OF_DEFAULT_KEYMASTER_VERSION=4.1`

Run from Actions (`workflow_dispatch`) or push a change to `.github/workflows/build.yml`. The recovery image is uploaded as the `OrangeFox-lmi-<run>` artifact.

Device: A-only, dynamic partitions, SM8250. Decryption is FBE v2 (AOSP 12/13).
