# ZTE ZXHN G7615 V1（ZX279132 / 电信版 vid=91）项目主页与进展记录

> **AI 制作声明 / 关于作者**
>
> 我是一个个人新手，没有底层驱动开发、固件反编译或内核调试的专业技术能力。本仓库里针对 G7615 V1 的分析、反汇编对照、驱动补丁、构建、刷机、测试和文档，全部是在我授权下由 AI（Doubao 办公智能体）逐步完成的；我本人负责提供设备、执行物理按键/上电和确认发布。项目基于上游 [`fxfall/ZWRT`](https://github.com/fxfall/ZWRT) 修改，不是上游官方支持状态；所有结论都以本机实机日志为准，欢迎社区和上游直接指出错误，帮助改进。

## 1. 当前状态速览

| 项目 | 状态 |
| --- | --- |
| 机型 | ZTE ZXHN G7615 V1 电信版（CT），`product_vid=91` |
| SoC / 内存 / 闪存 | ZX279132（4× Cortex-A53）/ 512 MiB DDR / 256 MiB SPI-NAND `MT29F2G01ABAGDWB` |
| U-Boot | Syzygy M6.17-OPEN（`G7615-V1-M6`，`prod-single-104` 布局，Web Recovery `192.168.113.1`） |
| 当前验证固件 | ZWRT 25.12-SNAPSHOT，Linux 7.3.9，`r0-cd798d8`（R47 final） |
| 镜像文件 | `zwrt-zte-zx279133-zte_g7615-squashfs-sysupgrade-r47-final.bin` |
| 镜像大小 | 19,231,013 字节 |
| 镜像 SHA256 | `fd3174d214f2e7b74f87b2e724902ebfc135977a21e6ea082a647bdf7cb97f3f` |
| 已验证 | 双 MT7916 PCIe endpoint 枚举、双频 AP forwarding、LAN3 千兆、S09 EEPROM 预提取、标准 `sysupgrade` 保留配置/`-n`/OTA |
| 未验证 | XG-PON/10G-EPON 光链路、BOSA 校准、NPU/WOE 硬件卸载、IPTV、USB、2.5G LAN、其他运营商/硬件批次 |
| 适用边界 | **仅适用于 G7615 V1 CT vid=91 且已安装 Syzygy M6 U-Boot `prod-single-104` 布局的设备**；不要在原厂 ZTE U-Boot 2016.01 / BootWeb 旧布局上直接刷此镜像 |

## 2. 设备与分区

设备运行态实测 `/proc/mtd`：

| MTD | 大小 | 名称 |
| --- | --- | --- |
| mtd0 | 3 MiB | u-boot |
| mtd1 | 2 MiB | others |
| mtd2 | 2 MiB | parameter tags |
| mtd3 | 2 MiB | wlan |
| mtd4 | 4 MiB | wlan_ext |
| mtd5 | 12 MiB | kernel |
| mtd6 | 1 MiB | bootmeta |
| mtd7 | 104 MiB | rootfs |
| mtd8 | 125 MiB | rootfs_data |
| mtd9 | 1 MiB | bbt_reserved |

无线为两颗 MT7916 endpoint，分别挂两路 PCIe Root Complex：

- `0000:01:00.0 [14c3:7906]`（pcie0 @ `0x15200000`）
- `0001:01:00.0 [14c3:790a]`（pcie1 @ `0x15204000`）

DTS 中 pcie0 `max-link-speed=<1>`、pcie1 `<2>`，pcie0/1 启用、pcie2 disabled，三个 PCIe 节点均引用共享 `top_reset` 的 `ZX279133_TOP_RESET_PCIE_PHY`。

## 3. 我们做了什么

### 3.1 启动布局与标准 sysupgrade

- 放弃原厂 ZTE U-Boot 2016.01 + BootWeb 的 `bootcmd` 持久化路线，改用 Syzygy M6 U-Boot 的 `prod-single-104` 布局。
- 系统走标准 `sysupgrade`（kernel + rootfs + rootfs_data），不再依赖 BootWeb 恢复链。
- 最终 R47 final 镜像 `r0-cd798d8` 已实机验证三条升级路径：保留配置 `sysupgrade`、清配置 `sysupgrade -n`、以及最终镜像 OTA 升级；升级后重启正常，双频和有线正常，无 Oops/panic/watchdog。

### 3.2 PCIe / SerDes 按 OEM 4.19.136 反汇编对齐

我们的 `target/linux/zte/patches-7.3/242-pci-zx279133-pcie.patch`（1,635 行驱动源码）是按 G7615 V1 CT 原厂 4.19.136 内核反汇编逐段对齐的路径，包括：

- `TOP+0x60` 500us/500us 复位脉冲；
- PHY0 冷启动/暖启动两遍路径（读取 `CSR+0x10d0 bit14` 判断 warm）；
- PHY1/2 pre/post + lanes 逻辑；
- 固定 500ms/250ms 等待计数；
- 最终清 `SYS+0x40/0x48/0x4c BIT0`；
- OEM MSI/DBI 编程；
- `link_up` 读取 `DBI 0x72c & 0x20000010 == 0x10`；
- `probe` 设置 `max_link_speed=3`；
- `host_init` 对 `zx279132` 早返回且不写 `INT_EN`。

### 3.3 MT7916 校准数据预提取

- 新增 `S09zte-wlan-caldata-prepare`（`target/linux/zte/zx279133/base-files/etc/init.d/zte-wlan-caldata-prepare`），在 `S10boot`/`kmodloader` 之前从只读原厂 `wlan`/`wlan_ext`/`usercfg` 分区提取 4 KiB EEPROM 到 `/tmp/zte-wlan/mt7916_eeprom.bin`；
- 幂等创建 `/lib/firmware/mediatek/mt7916_eeprom.bin -> /tmp/zte-wlan/mt7916_eeprom.bin`；
- 保留原 hotplug `11-mt7916-caldata` 作为兜底；不写入、不修改任何原厂校准分区；
- 启动日志不再出现 `pre-stage failed` / `Direct firmware load ... failed` / `sysfs fallback`。

### 3.4 验证结果

- R47 版本连续冷启动回归通过：每次 `0000:01:00.0 [14c3:7906]` 和 `0001:01:00.0 [14c3:790a]` 均枚举；`phy0-ap0` / `phy1-ap0` 进入 forwarding；`lan3` 1000Mbps/Full；无 Oops/panic/watchdog；
- 最终镜像 `r0-cd798d8` 三条 sysupgrade 路径通过；
- 本机实测日志与记录保存在项目本地目录 `logs/`（不属于本仓库时以本页结论为准）。

## 4. 与上游 next 的对比与最新实测

上游 `fxfall/ZWRT` 在 2026-12-19 对 `242-pci-zx279133-pcie.patch` 有多次提交（`75ec9d6`、`8baf0fd`、`f8b835e`）。我们把上游 `next @ 18b484b` 最新 `242` 驱动（1,403 行源码）**单变量替换**进可启动的 R47 基线（只替换 242 补丁，其他 R47 文件不动），构建测试镜像 `r0-7b19d76`（SHA256 `f15560d7c3a3cfd3ec50c9a1a74c60cf10b8d1d7d76e0afe350395735f29ad8a`）。

实机结果：**失败**。

```text
[    2.227900] WARNING: at reset_control_assert+0x184/0x1e0, CPU#0: kworker/u17:1/49
[    2.387226]  reset_control_assert+0x184/0x1e0 (P)
[    2.391928]  zx279133_pcie_phy_reset_pulse+0xbc/0x11c
[    2.396976]  zx279133_pcie_host_init+0x548/0x980
[    2.401588]  dw_pcie_host_init+0x2a8/0x5a8
[    2.405683]  zx279133_pcie_probe+0x2f0/0x954
[    2.607172] zx279133-pcie 15200000.pcie: ZX279132 PCIe PHY ready (phy0=0x7ffe0777 phy3c=0x00000000 phy1dc=0x002f0048)
[   62.657156] rcu: INFO: rcu_sched detected stalls on CPUs/tasks:
[   62.673665] rcu: 	0-...0: (0 ticks this GP) idle=c5bc/1/0x4000000000000000 softirq=227/227 fqs=1201
[   62.689230] Sending NMI from CPU 1 to CPUs 0:
```

- 没有出现 `iATU: unroll T...`、`PCIe Gen.2 x1 link up`、`14c3:7906/790a` 枚举；
- 62 秒触发 RCU stall，CPU0 卡死，HTTP 无响应，需物理进入 M6 WPS 恢复模式重新刷回 R47 final；
- 恢复 R47 后 HTTP 200、双 endpoint、双 AP、lan3 1000M 正常。

**结论**：目前上游最新 `242` 驱动不能直接替代我们的 OEM 对齐路径；该测试已如实反馈到上游 issue：[`fxfall/ZWRT#348`](https://github.com/fxfall/ZWRT/issues/348) 。注意这是单变量控制实验（只替换 242 补丁，不是完整重编上游 `next`），如果上游认为差异来自其它 DTS/配置提交，欢迎指出，我们可以按指定 commit 再验证完整 `next` 镜像。

## 5. 标准刷机说明

### 5.1 前置条件与警告

- **仅适用于 G7615 V1 电信版 vid=91 + Syzygy M6 U-Boot `prod-single-104` 布局**；
- 刷机前务必备份完整 SPI-NAND（至少 mtd0–mtd9），**绝对不要擦除或覆盖 mtd0（u-boot）**；
- 如果设备仍是原厂 ZTE U-Boot 2016.01 / BootWeb 旧布局，必须先完成 M6 U-Boot 与分区布局迁移，不要直接刷本镜像；
- 其他运营商版本、G7615V2、其他硬件批次未在本轮验证。

### 5.2 方式 A：M6 Web 恢复模式（救砖 / 首次刷入）

设备进入 M6 恢复模式后，恢复口地址为 `192.168.113.1`，内置 DHCP；PC 可设置静态地址 `192.168.113.108/24`。以下命令在 PC PowerShell 中执行（工作目录放镜像所在目录）：

```powershell
# 0) 可选：确认恢复模式在线
curl.exe -s -S --max-time 5 http://192.168.113.1/status

# 1) 上传镜像到恢复模式
curl.exe -s -S --max-time 60 -F "file=@zwrt-zte-zx279133-zte_g7615-squashfs-sysupgrade-r47-final.bin" http://192.168.113.1/upload

# 2) 计算镜像 SHA256 前 8 位（本镜像应为 fd3174d2）
$sha = (Get-FileHash -Algorithm SHA256 -Path .\zwrt-zte-zx279133-zte_g7615-squashfs-sysupgrade-r47-final.bin).Hash.ToLower()
$sha.Substring(0, 8)

# 3) 提交刷写（reset_data=1 清空配置/overlay，但不触碰原厂 wlan/wlan_ext/usercfg 校准分区）
curl.exe -s -S --max-time 120 -X POST "http://192.168.113.1/flash-combo?confirm=$($sha.Substring(0,8))&reset_data=1"
```

- 刷写完成后设备**不会自动重启**：确认返回 `ok:true` 且 SHA256 一致后，**物理断电，再正常上电（不要按 WPS）**；
- 等待约 35–45 秒进入 OpenWrt；PC 网卡恢复为 `192.168.1.108/24`（或 DHCP），访问 `http://192.168.1.1/` 应返回 LuCI 页面（HTTP 200）。

### 5.3 方式 B：标准 sysupgrade（推荐日常升级）

设备管理口 `192.168.1.1`，PC `192.168.1.108/24`。在 PC 上启动临时 HTTP 服务（Python 3）：

```powershell
python -m http.server 8000 --bind 0.0.0.0 --directory .
```

在设备串口 console（COM3，115200 8N1，root shell）或 SSH 中执行：

```sh
wget -O /tmp/r47-final.bin http://192.168.1.108:8000/zwrt-zte-zx279133-zte_g7615-squashfs-sysupgrade-r47-final.bin
sha256sum /tmp/r47-final.bin
# 必须等于 fd3174d214f2e7b74f87b2e724902ebfc135977a21e6ea082a647bdf7cb97f3f

sysupgrade -T /tmp/r47-final.bin
# 必须返回 0

# 保留配置升级
sysupgrade /tmp/r47-final.bin

# 或：清空配置升级（清 overlay）
sysupgrade -n /tmp/r47-final.bin
```

设备会自动写入并重启，约 35–45 秒后恢复服务。也可以在 LuCI 的“系统 → 备份/升级”上传同一镜像；首次验证建议先执行 `sysupgrade -T` 预检。

### 5.4 刷机后验收清单

通过串口（COM3，115200）或 SSH 检查：

```sh
cat /etc/openwrt_release
# 期望 DISTRIB_REVISION='r0-cd798d8'

cat /proc/mtd
# 期望 mtd5 kernel 12M、mtd7 rootfs 104M、mtd8 rootfs_data 125M、mtd9 bbt_reserved 1M

readlink -f /lib/firmware/mediatek/mt7916_eeprom.bin
# 期望 /tmp/zte-wlan/mt7916_eeprom.bin

dmesg | grep -Ei 'pre-stag|Direct firmware load|sysfs fallback|14c3:7906|14c3:790a|phy0-ap0.*forwarding|phy1-ap0.*forwarding|lan3: Link is Up|Oops|Kernel panic|watchdog'
```

串口/日志预期关键行（按顺序）：

- `zte-wlan-caldata: pre-staged MT7916 EEPROM before probe (/tmp/zte-wlan/mt7916_eeprom.bin -> /lib/firmware/mediatek/mt7916_eeprom.bin)`
- `pci 0000:01:00.0: [14c3:7906] type 00 class 0x028000 PCIe Endpoint`
- `pci 0001:01:00.0: [14c3:790a] type 00 class 0x028000 PCIe Endpoint`
- `phy0-ap0` / `phy1-ap0` 进入 forwarding
- `lan3: Link is Up - 1000Mbps/Full`

必须确认**没有**以下失败行：`pre-stage failed`、`Direct firmware load for mediatek/mt7916_eeprom.bin failed`、`Falling back to sysfs fallback`、`Oops`、`Kernel panic`、`watchdog reset`、`BUG:`。

补充说明：`mt7915e ... eeprom load fail, use default bin` 是驱动正常回退路径之一——它先尝试 DT/NVMEM 板级 EEPROM 返回 `-EINVAL`，随后通过 `request_firmware()` 加载 `mediatek/mt7916_eeprom.bin`；S09 已在 probe 前准备好该文件，因此不会走 sysfs fallback。设备串口 console 默认自动 root 登录；SSH root 密码未在首次启动时自动设置，需要时在串口执行 `passwd` 设置。

### 5.5 回滚 / 失败处理

- 升级失败或无法启动：重新进入 M6 Web 恢复模式（断电后按住 WPS 上电，等待恢复口 `192.168.113.1` 在线），使用“方式 A”重新上传 R47 final 镜像刷写；
- `reset_data=1` 会清空配置和 overlay，但不会触碰只读 `wlan` / `wlan_ext` / `usercfg` 校准分区；S09 会在下次启动自动重新提取 EEPROM；
- 不要尝试擦除 mtd0；如果刷入实验性驱动失败，最坏情况需要物理进 WPS 恢复模式，请确保身边能物理接触设备。

## 6. 相关讨论与上游链接

- 我们的仓库：https://github.com/wangbowen0326-hub/ZWRT
- 上游仓库：https://github.com/fxfall/ZWRT
- 我们向上游提交的实机反馈：[fxfall/ZWRT#348](https://github.com/fxfall/ZWRT/issues/348)
- BootWeb issue #5（旧路线 `.flags`/`bootcmd` 讨论）：[czghzh/BootWeb#5](https://github.com/czghzh/BootWeb/issues/5)
- 上游相关背景 issue：#49（G7615 PCIe 冷启参考）、#53（G7615V2 冷启）、#146/#147（G7615 分区布局）、#201（G7615 V1 全面验证）、#268（G7615 V1 + M6 的 WOE RX 问题）

## 7. 已知限制与后续计划

- 当前只验证了有线 LAN3 1G、双频 Wi-Fi AP 与标准 `sysupgrade`；**未验证** XG-PON/10G-EPON 光链路、BOSA 校准、NPU/WOE 硬件卸载、IPTV、USB、2.5G LAN；
- 本次上游 242 驱动测试是单变量实验，不是完整 `next` 全量编译；如果上游需要，我们可以按指定 commit 验证完整 `next`；
- 尚未向上游提交 PR；避免在未 rebase/未回归的情况下制造冲突；
- 后续进展优先更新本仓库 README/本页与 GitHub Release；只有出现新的实机结论或上游需要配合验证时，再到上游 issue #348 回复并附本仓库链接，不把上游 issue 当更新日志。
- 持续更新记录：
  - 2026-12-19：R47 final 完成三路径 sysupgrade 验证；完成上游 `next @ 18b484b` 242 驱动单变量失败测试；发布上游 issue #348 与 BootWeb #5 回复。

---

*再次说明：作者是个人新手，本项目全部由 AI（Doubao 办公智能体）在作者授权下完成；如果内容有错误或表述不当，欢迎直接指出。*
