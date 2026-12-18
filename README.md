# Linksys MX4300 PPE-NSS 固件

本项目基于 [JuliusBairaktaris/Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)，专门为 Linksys MX4300（LN1301）构建 OpenWrt 固件。构建源使用 [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) 的 `ppe-nss` 分支，并沿用其 PPE 有线加速与 NSS Wi-Fi 数据路径。

> **当前状态：** 社区维护的滚动构建配置，目标设备为 MX4300。每次 Release 是否可用，以对应 Actions 构建结果和发布说明为准；首次构建或更改包配置后请先检查构建记录。

## 设备信息

| 项目 | 规格 |
|---|---|
| 设备 | Linksys MX4300 / LN1301 |
| SoC | Qualcomm IPQ8174，四核 ARM Cortex-A53 |
| 内存 | 2 GB |
| 闪存 | 1 GB NAND |
| 无线 | 三频 Wi-Fi 6，AX4200 |
| 有线 | 1 个千兆 WAN、3 个千兆 LAN |

本固件只适用于 **MX4300（LN1301）**。不要把它刷到外观相似但设备树、分区或 U-Boot 环境不同的 Linksys HomeWRK / MX4300S 等型号。

## 固件路线与加速

本项目采用上游 PPE 驱动与 NSS Wi-Fi 路径的组合：

- **有线路由和 NAT：** Qualcomm PPE 通过 OpenWrt fw4 硬件 flowtable 工作；PPE 也用于交换、桥接和 tc 队列/QoS。
- **SQM：** 使用适配 PPE 的 `sqm-scripts` / `hw_ppe.qos` 配置和 `luci-app-sqm`。
- **Wi-Fi：** 使用 `nss-wifi-drv` 与 NSS 固件承载 ath11k Wi-Fi 数据路径，默认开启。
- **不包含旧式 vendor NSS 网络栈：** 本项目不使用 LiBwrt 路线中的 ECM、`qca-nss-drv-qdisc`、`sqm-scripts-nss` 或旧 NSS 负载页面。两种驱动栈不能混装。

如需关闭 NSS Wi-Fi offload，可在路由器 SSH 中运行：

```sh
uci set nss-wifi.general.offload='0'
uci commit nss-wifi
reboot
```

## 内置软件

### 代理与联网

- Passwall2，默认选择 sing-box
- chinadns-ng、dns2socks、ipt2socks、microsocks、tcping
- v2ray-geoip、v2ray-geosite 分流数据
- mwan3 双 WAN、DDNS、WireGuard、Tailscale、ACME

### LuCI 管理与监控

- Vantage 主题与仪表盘、LuCI Dashboard
- SQM、usteer、Wi-Fi 定时
- 统计图表、nlbwmon 流量统计、温度监控
- ttyd、命令管理、文件管理、软件包管理
- 高级重启、Wake-on-LAN、watchcat、BCP38

### 存储、共享与排障

- USB 存储、ext4（目标默认）、exFAT、NTFS3
- ksmbd 文件共享、USB 网卡支持、USB 设备工具
- OpenSSH、curl、htop、iperf3、tcpdump
- TUN、WireGuard 内核模块、BBR、ramoops 崩溃记录

完整选包见 [MX4300 配置](devices/ipq807x-1g/config) 与 [公共配置](devices/common/config)。构建前会运行 `make defconfig` 并检查所选符号是否保留；不可用或依赖不满足的包会让构建失败，而不是静默生成不完整镜像。

## 下载与安装

固件通过 GitHub Actions 构建，成功后发布在 [Releases](https://github.com/ywgf88/mx4300-ppe-nss/releases)。下载文件名中带 `linksys_mx4300-squashfs-sysupgrade.bin` 的镜像，并核对 Release 中的 SHA256。

**当前工作流只构建 sysupgrade 镜像，不生成 factory 或 initramfs 救援镜像。**

- 如果设备还在 Linksys 原厂系统，先按 [OpenWrt MX4300 设备说明](https://openwrt.org/toh/linksys/mx4300) 安装官方 OpenWrt，再刷本项目的 sysupgrade 镜像。
- 如果设备已经运行 OpenWrt，可通过 LuCI「系统 → 备份/升级」或 SSH 的 `sysupgrade` 安装。
- 从官方 OpenWrt 或其他固件切换到本项目时，建议先备份配置，并在确认能恢复后再升级；不同固件分支的内核、驱动和软件包仓库可能不兼容，首次切换不要保留旧配置。
- 刷机前确认设备确为 MX4300/LN1301，并保留可用的恢复方式。不要擦写 U-Boot、校准数据或环境分区。

## GitHub Actions 构建

打开仓库的 **Actions → Build → Run workflow** 可手动启动。也会在 MX4300 配置、补丁或构建工作流变更时自动构建；定时任务会检查上游更新。首次全量构建可能需要数小时。

成功的 Release 通常包括：

- MX4300 sysupgrade 镜像及 SHA256
- 构建配置和版本信息
- ImageBuilder 和 overlay 文件，供后续查看或自定义

GitHub Actions 运行记录：[查看构建](https://github.com/ywgf88/mx4300-ppe-nss/actions)。

本项目会从 Passwall2、Passwall packages 和 Vantage 等第三方 feeds 取包；这些 feed 当前跟踪其 `main` 分支。因此，不同时间构建的附加软件版本可能变化。以 Release 对应的构建信息和软件包清单为准。

构建系统会在仓库 `gh-pages` 分支发布匹配本次内核的目标包和 kmod feed。若要让设备使用项目自身的在线更新/包仓库页面，需在仓库 Settings → Pages 中启用从 `gh-pages` 分支根目录发布。Release 镜像仍可从 GitHub Releases 下载。

## 闪存与 app2_data

MX4300 的 NAND 虽为 1 GB，但闪存由双系统槽、恢复和设备数据等多个分区组成，不能把总闪存容量当作单个可用根分区。本项目目前**不会修改分区布局，也不会格式化或挂载 app2_data**，避免触碰可能保留的原厂数据。

## 项目来源

- [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder)：构建工作流与 MX4300 PPE-NSS 方案基础
- [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss)：OpenWrt 构建源
- [nss-packages](https://github.com/JuliusBairaktaris/nss-packages)：NSS 固件 feed
- [OpenWrt](https://openwrt.org/)：系统与设备支持

## 反馈

遇到问题时，请附上设备型号、Release 标签、构建链接，以及 `logread` 和 `dmesg` 中相关日志。请不要公开 Wi-Fi 密码、VPN 配置、访问令牌或其他凭据。
