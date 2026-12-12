# 设备固件

[English](README.md) · **简体中文**

本目录包含华为 MateBook E Go（Gaokun3 / SC8280XP）的固件。打包前按 [SHA256SUMS](SHA256SUMS) 校验。原生固件包将文件安装在 `/usr/lib/firmware/` 下，通用固件覆盖文件放在 `updates/` 中。

## 文件与来源

- `qcom/a660_{sqe.fw,gmu.bin}` 提供 Adreno 690 GPU / GMU 微码，来自 linux-firmware。
- `qcom/sc8280xp/HUAWEI/gaokun3/qcdxkmsuc8280.mbn` 是 GPU zap shader，来自华为 Windows 驱动。
- `qca/wcnhpbtfw21.tlv`、`qca/wcnhpnv21g.bin` 提供 WCN6855 蓝牙固件和 NVM，来自 linux-firmware。
- `ath11k/WCN6855/hw2.0/{amss,board-2,m3,regdb}.bin` 是 WCN6855 Wi-Fi 固件，来自 linux-firmware。`hw2.1` 链接到 `hw2.0`。`board-2.bin` 包含 `qmi-chip-id=18` 对应的 `HW_GK3` 别名。
- `qcom/sc8280xp/HUAWEI/gaokun3/{qcadsp,qccdsp,qcslpi,qcvss}8280.mbn` 分别提供 ADSP、CDSP、SLPI 与 Iris/Venus 固件，来自华为 Windows 驱动。
- `qcom/sc8280xp/HUAWEI/gaokun3/audioreach-tplg.bin` 和 `SC8280XP-HUAWEI-GAOKUN3-tplg.bin` 为 AudioReach 拓扑文件及链接，来自 audioreach-topology，支持四通道录音和 USB-C DisplayPort 播放（`DISPLAY_PORT_RX_0/1`）。
- `qcom/sc8280xp/HUAWEI/gaokun3/{adspr,adspua,battmgr,cdspr}.jsn` 是 pd-mapper 服务映射，来自华为 Windows 驱动。
- `fingerpr.mbn` 和 `gaokun3-goodix-cfg.bin` 分别为指纹 QSEE TA 与汇顶 GDIX5125 配置模板，来自华为 Windows 驱动。路径由镜像的内核参数指定。

## 其他组件

传感器虚拟文件系统配置由 [packages](https://github.com/gaokun3/packages/blob/main/files/gaokun3-sensors/README.zh-CN.md) 维护。RSCS.bin 位于 [companion](../companion/)。仅供 Android 使用的人脸解锁、降噪 NPU 模型、麦克风阵列波束成形权重及音效动态库不在本仓库中。
