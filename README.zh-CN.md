# Gaokun3 固件

[English](README.md) · **简体中文**

本仓库维护华为 MateBook E Go 2023（Gaokun3 / SC8280XP）的设备固件与 DSP 配套数据。[gaokun3/packages](https://github.com/gaokun3/packages/blob/main/platform/README.zh-CN.md) 固定本仓库的一个提交，构建 DEB、RPM 和 Arch 包。[gaokun3/build](https://github.com/gaokun3/build/blob/main/README.zh-CN.md) 在镜像内安装已发布的软件包。

| 路径 | 内容 |
| --- | --- |
| [VERSION](VERSION) | 固件版本。打包修订号由 packages 维护。 |
| [firmware/](firmware/README.zh-CN.md) | 内核固件、设备数据、来源说明及校验清单 |
| [companion/](companion/) | RSCS.bin 等 DSP 配套数据及独立校验清单 |

## 验证文件

```bash
(cd firmware && sha256sum --strict -c SHA256SUMS)
(cd companion && sha256sum --strict -c SHA256SUMS)
```

保留符号链接。修改固件或配套数据时，同步更新来源说明、相应校验清单和 VERSION。在 [platform/versions.env](https://github.com/gaokun3/packages/blob/main/platform/versions.env) 固定已审核的提交。只打包固件时选择 `firmware`，完整升级验证选择 `all` 和 `image_smoke=true`。发布另行执行。

## 来源与再分发

迁移时的初始快照与 [gaokun3/build 的 e92c63b](https://github.com/gaokun3/build/tree/e92c63b237c6b11487277d0062c3907303dc21a8) 一致。原始固件与配套文件来自 [304d995](https://github.com/gaokun3/build/tree/304d99587ae46edc9b4218b2cd7716cb7ea555dc)。既有 Release 保留原来源记录。

本仓库包含 Linux 固件和从华为 Windows 驱动提取的厂商二进制文件。后者的具体再分发条款尚未独立核实。本仓库不授予额外许可，打包时须保留上游声明和来源信息。
