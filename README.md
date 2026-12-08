# ImmortalWrt-OpenWRT-CI (Qihoo 360T7 / 128MB NAND / 512MB RAM)

专为 **360 T7（Qihoo 360T7 / MediaTek MT7981B Filogic / 128MB SPI-NAND / 512MB RAM）** 打造的轻量无线路由云编译项目，完整继承母版 [`RE-CS-07-HWRT`](https://github.com/bluehj777/RE-CS-07-HWRT) 与 [`Huasifei-WH3000-Pro-HWRT`](https://github.com/bluehj777/Huasifei-WH3000-Pro-HWRT) 的全部通用打磨成果。

本项目参考了 [VIKINGYFY/OpenWRT-CI](https://github.com/VIKINGYFY/OpenWRT-CI)，针对 128MB NAND（108MB UBI 分区）与无 USB 纯无线硬件形态进行了深度精简，兼顾开箱即用与充裕的 `/overlay` 剩余空间。

---

## 一、 硬件适配与刷机注意事项

- **目标设备**：`qihoo_360t7`（原厂 MTD 8 分区 + 108MB `ubi` 布局，非全盘重划版 `qihoo_360t7-ubi`）
- **上游源码**：`https://github.com/VIKINGYFY/immortalwrt.git`（`owrt` 分支，Linux `6.18` 内核 + OpenSSL `3.5.x`）
- **固件与引导产物说明（重要防刷砖提醒）**：
  - 本项目编译产出主线标准 FIT 镜像 `*-qihoo-360t7-squashfs-sysupgrade.itb`、`*-initramfs-recovery.itb` 及配套引导文件 `*-qihoo-360t7-bl31-uboot.fip`。
  - 若设备当前运行早期 `hanwckf` 闭源 U-Boot（旧 `.bin` 分区卷 `kernel`+`rootfs`），**请勿直接在旧系统网页盲刷 `.itb`**；需先通过 U-Boot 更新支持 FIT (`fit` 卷) 的配套 `bl31-uboot.fip` 后再刷入 `sysupgrade.itb`。
- **MT7981B 硬件加速与内存优化**：
  - **双频 WiFi 6 (`2.4G + 5G`)**：保留 `kmod-mt7915e`、`kmod-mt7981-firmware`、`mt7981-wo-firmware`（WED 无线卸载固件）与 `wpad-openssl`，默认开启 `flow_offloading=1` + `flow_offloading_hw=1`（PPE + WED 硬件流量卸载）
  - **NAT、加密与 ZRAM**：内置 **SONiC FullCone NAT**（`fullconenat-sonic` + `luci-app-fullconenat-sonic`）、`kmod-cryptodev` + `kmod-tls` 以及 `zram-swap` 内存压缩交换
  - **无用外设彻底裁剪**：彻底移除无硬件接口的 USB/磁盘/Samba4/5G/GPS/风扇组件，释放约 `65MB+` `/overlay` 可用空间
- **双包管理格式支持（`PKG_FMT`）**：
  - 手动触发构建时可自由选择输出 **`ipk`（默认，`opkg`）**、**`apk`（`apk-tools`）** 或 **`both`（双机并行同时构建 IPK 与 APK 两套固件及独立缓存）**

---

## 二、 系统预设与软件包分层

- **基础管理信息**：
  - 管理地址：`http://192.168.88.1` 或 `https://192.168.88.1`（HTTP 80 / HTTPS 443 双栈监听不强制跳转，RSA 2048 自签名证书，放行私网访问）
  - 主机名 / 密码：`HWRT` / 无初始密码
  - 默认双频 WiFi：**`HWRT-2G`** 与 **`HWRT-5G`**（密码均为 `12345678`，国家码 `CN`）
- **核心内置应用 (`=y`)**：
  - 集成 Argon 主题、HomeProxy（配套 `sing-box` 与 `.srs` 规则集，状态检测强制 IPv4 `-4`）、Tailscale（原生 JS 社区版，默认注入 `TS_DEBUG_DISABLE_SRC_VALID_MARK=1` 与 `disable_fw_config=1` 防分流断流）、ARP 绑定、UPnP（默认开启+0速率自适应）、DDNS（含 Cloudflare / DNSPod）、frp 客户端、网络唤醒（WOL Ultra）、在线终端监控（Onliner）、定时重启、释放内存、TTYD（已修复 lws 5.1 循环退出，默认关闭按需开启）、uHTTPd 管理与 OpenConnect。
- **按需扩展包 (`=m`，打包进 `snapshots/` 自建源)**：
  - PassWall2（含 `xray-core`）、OpenClash、Nikki、MosDNS、SmartDNS、Lucky、EasyTier、ZeroTier、NATMap、Socat、MWAN3、SQM、ACME、WireGuard、AdvancedPlus 及三大运营商 IPTV 全家桶（`rtp2httpd`、`msd_lite`、`udpxy`、`xupnpd`、`omcproxy` 等）。
- **自建镜像源隐私保护与官方补充源**：
  - 公开仓库与固件内置占位域名 `https://xxx.xxxx.xxx/mirror/open/Immortalwrt/snapshots`；刷机后在 SSH 执行 **`set-mirror <您的真实域名>`** 即可一键切换（自动兼容 `opkg` 与 `apk`）
  - `APK` 固件自动配置官方稳定版 `packages-25.12` 补充源并内置 `immortalwrt-25.12.pem` 公钥；`IPK` 固件在 `customfeeds.conf` 预置带注释的 `packages-24.10` 补充源备忘

---

## 三、 GitHub Actions 工作流说明（全手动触发）

本项目所有工作流均已关闭 `schedule/cron` 定时计划，统一采用手动按需触发：

| 工作流名称 | 文件路径 | 用途与触发时机 |
| :--- | :--- | :--- |
| **`MTK-ALL`** | `.github/workflows/MTK-ALL.yml` | **主力正式固件编译入口**：手动选择 `ipk` / `apk` / `both` 编译并自动发布 GitHub Releases |
| **`WRT-TEST`** | `.github/workflows/WRT-TEST.yml` | **配置核验与排错入口**：默认勾选 `TEST=true`，约 3~5 分钟快速生成并导出最终 `.config` |
| **`WRT-CORE`** | `.github/workflows/WRT-CORE.yml` | **公用编译核心流水线**：供上述入口内部调用（含宿主 Rust/Go/LLVM 加速与独立缓存世代轮替） |
| **`Auto-Clean`** | `.github/workflows/Auto-Clean.yml` | **旧版本清理**：手动触发清理过期 Releases（保留最新 9 个）与运行日志，完成后联动触发 `MTK-ALL` |
| **`Cache-Clean`** | `.github/workflows/Cache-Clean.yml` | **编译缓存清空**：仅在怀疑缓存污染、需彻底重建交叉编译工具链时手动触发 |
