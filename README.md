# Gaokun3 firmware

**English** · [简体中文](README.zh-CN.md)

Device firmware and DSP companion data for the Huawei MateBook E Go 2023 (Gaokun3 / SC8280XP). [gaokun3/packages](https://github.com/gaokun3/packages/tree/main/platform) selects a commit from this repository and builds the DEB, RPM and Arch packages. [gaokun3/build](https://github.com/gaokun3/build) installs the released packages.

| Path | Contents |
| --- | --- |
| [VERSION](VERSION) | Firmware version. The packaging revision is managed in packages. |
| [firmware/](firmware/README.md) | Kernel firmware, device data, file origins and checksums |
| [companion/](companion/) | DSP companion data including RSCS.bin and a separate checksum file |

## Verify a checkout

```bash
(cd firmware && sha256sum --strict -c SHA256SUMS)
(cd companion && sha256sum --strict -c SHA256SUMS)
```

Keep symlinks intact. When changing payloads, update the provenance notes, affected checksums and VERSION. Pin the reviewed commit in [platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env). Run the platform workflow with `firmware` for packaging or `all` and `image_smoke=true` for upgrade validation. Publication is a separate step.

## Origin and redistribution

The initial snapshot matches [gaokun3/build at e92c63b](https://github.com/gaokun3/build/tree/e92c63b237c6b11487277d0062c3907303dc21a8). The original firmware and companion bytes came from [304d995](https://github.com/gaokun3/build/tree/304d99587ae46edc9b4218b2cd7716cb7ea555dc). Existing releases keep their original source references.

The collection includes Linux firmware and vendor binaries extracted from Huawei Windows drivers. The precise redistribution terms for the vendor binaries have not been independently verified. This repository grants no additional license. Preserve upstream notices and provenance in packages.
