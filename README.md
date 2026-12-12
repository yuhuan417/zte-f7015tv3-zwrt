# ZTE ZXHN F7015TV3 (ZWRT / ZX279133) 单线纯桥接 + 原生 NPU 硬件卸载 + IPTV 完整部署指南

本仓库整理了一套在 **ZTE ZXHN F7015TV3（中兴 ZX279133，133s 安全启动，512 MiB DDR，256 MiB SPI-NAND，1× 2.5G RTL8221B + 3× 1G，GN28L97 光模块）** 上基于 **[fxfall/ZWRT](https://github.com/fxfall/ZWRT)**（Linux `7.3.7` / ImmortalWrt `25.12-SNAPSHOT`）实机验证通过的完整生产方案，适用于 **北京联通 10G-EPON（10G/1G 非对称）** 及类似双 VLAN IPTV 桥接场景。

与姊妹仓库 [`yuhuan417/nokia-xg040g-mf-ponwrt`](https://github.com/yuhuan417/nokia-xg040g-mf-ponwrt) 保持 **100% 交换机/路由器拓扑兼容**（单线 `lan1` 2.5G 承载 U1 管理 + T10 WAN + T20 IPTV），拔光纤与网线即可直接互换上线，下游设备零改动。

> **仓库边界**：本仓库只包含与具体线路无关、可直接复用的机型工程内容——内核补丁、配置模板（`<YOUR_...>` 占位符）、运行脚本、拓扑与刷机文档。真机实配值（运营商登记 ONU MAC、管理 IP、割接记录）与抓包、固件备份等一次性产物不在此仓库。

## 核心特性

- **原生 NPU PPU `D-13 v2` 全线速硬件二层卸载**：无需第三方外挂内核模块，ZWRT 原生支持单线 `lan1` 同时硬件卸载 `br-wan`（`lan1.10 ↔ pon.3961` 自动改写 VLAN）、`br-iptv`（`lan1.20 ↔ pon.3964` 单播自动改写 VLAN + `pon.4000` 组播 IGMP Snooping 软桥）与 `br-lan`（3 座网桥全绿零 Reject，实测 CPU **95% idle / `0% sirq`**）。
- **内核补丁修复 `BR_ISOLATED` 与 `D-13 v2` 冲突**：提供 [`patches/724-net-zx279133-l2br-pon-isolated.patch`](patches/724-net-zx279133-l2br-pon-isolated.patch)，在严格保持 Linux `BR_ISOLATED` 语义与 LAN/Wi-Fi 隔离限制的前提下，放行 PON 桥接端口的 `isolated=1`，彻底消除 `br-iptv: pon_port_invalid`，让双 VLAN IPTV 同时拥有**内核原生防回流隔离**与**单播硬件加速**。
- **开箱即用 10G-EPON 10G/1G + CTC 3.0 OAM**：ZWRT 内置 `zte-pond` 原生支持 54 字节 CTC 3.0 ONU-SN、Triple Churning 与 MAC 克隆，无 95 秒踢下线问题（`dereg=0`、`eop_err=0`、`crc32=0`）。
- **IPTV 零 FDB 污染 + 稳定直播/换台/点播**：持久化 `pon.4000`（`learning=0 uflood=0 mflood=0 mrouter=0 isolated=1`）、`pon.3964`（`mrouter=2 isolated=1`）与 `lan1.20`（`fast_leave=1`），解决运营商 IPTV 网关同 MAC 跨 VLAN 3964/4000 导致的 FDB 漂移。
- **四层零暴露安全隔离**：PON / `br-wan` / `br-iptv` 零 IPv4/IPv6 + `nftables` `table bridge pon_guard` + 最小化 `fw4`（`policy drop`）+ 禁用 `odhcpd` & `dnsmasq` 仅监听 `lo`。

---

## 仓库目录结构

```text
.
├── README.md                                       # 本指南（编译、刷机、部署与验收）
├── LICENSE                                         # GPL-2.0-only
├── patches/
│   └── 724-net-zx279133-l2br-pon-isolated.patch    # 允许 PON 网桥端口带 BR_ISOLATED 进入 D-13 v2 硬件卸载
├── configs/etc/                                    # 脱敏后的光猫完整配置模板
│   ├── config/{pon,network,firewall,dhcp,dropbear}
│   ├── init.d/{ponguard,iptv-bridge-tune}
│   ├── hotplug.d/net/30-iptv-bridge
│   ├── sysctl.d/99-pon-no-ipv6.conf
│   ├── pon-ssh-guard.nft
│   └── sysupgrade.conf.append
└── docs/
    ├── topology-and-vlans.md                       # 单线 lan1 2.5G 拓扑、交换机 A/B 与路由器 VLAN 规划
    ├── d13-pon-isolated-patch.md                   # ZX279133 D-13 v2 硬件不变量分析与 /rom 模块加载机制说明
    └── flash-layout-and-troubleshooting.md         # F7015TV3 闪存分区对照（严禁套用 F7005MV3!）、TTL 刷机避坑与排障
```

---

## Step-by-Step 从零编译与部署

> **前置准备**
> 1. **切勿直接套用 F7005MV3 的 `0x00700000` 偏移！** F7015TV3（`vid=1`）的 `parameter tags` 为 **4 MiB（`0x00500000..0x00900000`）**，标准 `zte_f7015tv3` profile 的 `kernel` 起点为 **`0x00900000`**。详见 [`docs/flash-layout-and-troubleshooting.md`](docs/flash-layout-and-troubleshooting.md)。
> 2. 备好你的运营商登记 **ONU MAC**（下文用 `<YOUR_PON_MAC>` 表示），以及一个**不同的本地管理 MAC** 给 `br-lan`（`<YOUR_BR_LAN_MAC>`，例如保留 ZWRT 自动生成的独立 LA MAC 或把 `<YOUR_PON_MAC>` 末字节 +1）。
> 3. 首次从原厂刷入需要 **3.3V USB-TTL**（仅接 `TX`/`RX`/`GND`，`115200 8N1`）。

### 第 1 步：合入补丁并编译 ZWRT `zte_f7015tv3` 固件

本方案已基于 `fxfall/ZWRT` 提交 `327ba2cd2f`（Linux `7.3.7`）实机验证：

```bash
git clone https://github.com/fxfall/ZWRT.git
cd ZWRT
./scripts/feeds update -a
./scripts/feeds install -a

# 放入允许 PON 网桥端口带 BR_ISOLATED 的 D-13 v2 内核补丁
cp /path/to/zte-f7015tv3-zwrt/patches/724-net-zx279133-l2br-pon-isolated.patch \
   target/linux/zte/patches-7.3/

# 生成 zte_f7015tv3 单板配置（同时生成 initramfs.itb 与 squashfs-sysupgrade.bin）
cat > .config <<'EOF'
CONFIG_TARGET_zte=y
CONFIG_TARGET_zte_zx279133=y
CONFIG_TARGET_zte_zx279133_DEVICE_zte_f7015tv3=y
CONFIG_TARGET_ROOTFS_INITRAMFS=y
EOF

make defconfig
make download -j$(nproc)
make -j$(nproc)
```

编译产物位于 `bin/targets/zte/zx279133/`：
- `immortalwrt-zte-zx279133-zte_f7015tv3-initramfs.itb`（内存引导包）
- `immortalwrt-zte-zx279133-zte_f7015tv3-squashfs-sysupgrade.bin`（正式持久化包）

> **为什么需要编进固件而不是仅覆盖 `/overlay/lib/modules/.../npu.ko`？**
> `npu.ko` 在开机早期（约 `4.8s`）由 `/etc/modules-boot.d/*` 直接从只读 `/rom` 加载，早于 `/overlay` 挂载（约 `11s`），因此需通过 `sysupgrade` 将补丁版 `npu.ko` 打进 `/rom`。详见 [`docs/d13-pon-isolated-patch.md`](docs/d13-pon-isolated-patch.md)。

### 第 2 步：首次刷机（或已有 ZWRT 时直接在线 `sysupgrade`）

- **若机器已运行 ZWRT（方案 A `0x00900000` 分区）**：直接上传 `squashfs-sysupgrade.bin` 到 `/tmp/` 执行 `sysupgrade` 即可（无需 TTL）。
- **若机器为原厂系统**：先在 U-Boot 中留档 `printenv` / `mtd list`，用 TFTP 加载 `initramfs.itb` 纯内存启动并完整备份原厂只读分区（`mtd0`/`mtd1`/`mtd2` 及原厂系统），随后格式化 UBI 并 `sysupgrade -n`，最后在 U-Boot 设置 `0x00900000` 方案 A 环境变量：
  ```text
  setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),4m@0x500000(parameter tags),16m@0x900000(kernel),230m@0x1900000(ubi)'
  setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
  saveenv
  reset
  ```
  完整防冲突（家庭网关同为 `192.168.1.1` 时）TTL/TFTP 流程见 [`docs/flash-layout-and-troubleshooting.md`](docs/flash-layout-and-troubleshooting.md)。

### 第 3 步：按自身参数生成配置并推送到光猫

```bash
ONT="root@192.168.1.11"          # 首次接入若为临时 IP，改为当前光猫 IP
PON_MAC="aa:bb:cc:dd:ee:04"      # 替换为你的联通登记 ONU MAC
BR_LAN_MAC="aa:bb:cc:dd:ee:05"   # 替换为与 PON_MAC 不同的 br-lan MAC
ONT_MGMT_IP="192.168.1.11"       # 替换为光猫静态管理 IP（割接前可先用未占用临时 IP）

# 1) 备份现有配置
ssh "$ONT" 'mkdir -p /root/backup && tar czf /root/backup/pre-bridge-config.tar.gz -C / etc/config etc/sysctl.d 2>/dev/null || true'

# 2) 生成本地暂存配置并替换占位符
rm -rf /tmp/f7015tv3-stage && cp -a configs/etc /tmp/f7015tv3-stage
sed -i \
  -e "s/<YOUR_PON_MAC>/$PON_MAC/g" \
  -e "s/<YOUR_BR_LAN_MAC>/$BR_LAN_MAC/g" \
  -e "s/<ONT_MGMT_IP>/$ONT_MGMT_IP/g" \
  /tmp/f7015tv3-stage/config/network

# 3) 推送配置与脚本
for f in pon network firewall dhcp dropbear; do
  cat "/tmp/f7015tv3-stage/config/$f" | ssh "$ONT" "cat > /etc/config/$f"
done

cat /tmp/f7015tv3-stage/pon-ssh-guard.nft            | ssh "$ONT" 'cat > /etc/pon-ssh-guard.nft'
cat /tmp/f7015tv3-stage/sysctl.d/99-pon-no-ipv6.conf | ssh "$ONT" 'cat > /etc/sysctl.d/99-pon-no-ipv6.conf'
cat /tmp/f7015tv3-stage/init.d/ponguard              | ssh "$ONT" 'cat > /etc/init.d/ponguard && chmod 755 /etc/init.d/ponguard'
cat /tmp/f7015tv3-stage/init.d/iptv-bridge-tune      | ssh "$ONT" 'cat > /etc/init.d/iptv-bridge-tune && chmod 755 /etc/init.d/iptv-bridge-tune'
cat /tmp/f7015tv3-stage/hotplug.d/net/30-iptv-bridge | ssh "$ONT" 'mkdir -p /etc/hotplug.d/net && cat > /etc/hotplug.d/net/30-iptv-bridge && chmod 755 /etc/hotplug.d/net/30-iptv-bridge'
```

### 第 4 步：语法校验、服务自启与 `sysupgrade` 持久化登记

```bash
cat /tmp/f7015tv3-stage/sysupgrade.conf.append | ssh "$ONT" '
set -e
while IFS= read -r p; do
  [ -n "$p" ] || continue
  grep -qxF "$p" /etc/sysupgrade.conf 2>/dev/null || echo "$p" >> /etc/sysupgrade.conf
done

# 语法预检
fw4 check
nft -c -f /etc/pon-ssh-guard.nft

# 禁用 odhcpd，避免光猫向内网广播虚假 IPv6 前缀
/etc/init.d/odhcpd stop 2>/dev/null || true
/etc/init.d/odhcpd disable 2>/dev/null || true

# 启用二层隔离与 IPTV 桥防污染自启
/etc/init.d/ponguard enable
/etc/init.d/iptv-bridge-tune enable
sync
'
```

### 第 5 步：单线接入交换机、插光纤冷重启并验收

- 仅用光猫 **`lan1`（2.5G 口）** 接交换机 A 的 Hybrid Trunk 口（PVID 1：`U1` 管理、`T10` WAN、`T20` IPTV）；`lan2`~`lan4` 保持空置（作应急直连口，严禁插回交换机）。
- 插上光纤并断电冷重启（或 `reboot`），等待 ~40 秒后执行验收：

```bash
ssh "root@${ONT_MGMT_IP}" '
echo "=== 1. PON 注册、OAM 与光功率 ==="
zte-ponctl status

echo "=== 2. NPU D-13 v2 硬件二层卸载 ==="
cat /sys/kernel/debug/zx279133-l2br

echo "=== 3. lan1 速率与接口零 IPv6 暴露 ==="
ethtool lan1 | grep -E "Speed:|Duplex:|Link detected:"
ip -br addr

echo "=== 4. br-iptv 防污染标志、FDB 与 MDB ==="
for p in lan1.20 pon.3964 pon.4000; do
  d="/sys/class/net/$p/brport"
  echo "$p: learning=$(cat $d/learning) uflood=$(cat $d/unicast_flood) mflood=$(cat $d/multicast_flood) mrouter=$(cat $d/multicast_router) isolated=$(cat $d/isolated) fast_leave=$(cat $d/multicast_fast_leave)"
done
bridge fdb show dev pon.4000 | grep -v permanent || echo "(pon.4000 dynamic FDB empty)"
bridge -d mdb show

echo "=== 5. 二层隔离 ==="
nft list table bridge pon_guard
'
```

### 全绿验收标准（实机已验证）
- `zte-ponctl status`：`10gepon -> EPON_LINK_UP`、`LOS=0 PLL=1 CDR=1 SYNC=1`、`oam_discovery_complete=true`、`oam_ctc_version="0x30"`、`dereg=0`、`eop_err=0`、`crc32=0`、`Optical calibration (GN28L97): applied`。
- `cat /sys/kernel/debug/zx279133-l2br`：`ppu_armed=1`、`vid_key_active=1`、`active_count=3`、`pon_active_count=2`，**无任何 `reject[*]`**：
  - `slot[0]`：`br-iptv`（`pon=pon.3964 mcast=pon.4000 ports=lan1.20`）
  - `slot[1]`：`br-wan`（`pon=pon.3961 ports=lan1.10`）
  - `slot[2]`：`br-lan`（`ports=lan1..lan4`）
- `lan1` 协商 `2500Mb/s Full`；`pon.4000` 动态 FDB 为空，`mdb` 唯一 router port 为 `pon.3964`；`pon_guard` `pon_isolate` 丢包为 `0`；`br-wan`/`br-iptv`/`pon.*` 无任何 IPv4/IPv6 地址；CPU 保持 ~95% idle（`0% sirq`）。

---

## 致谢与参考

- [fxfall/ZWRT](https://github.com/fxfall/ZWRT) — ZTE ZX279133 开源固件、原生 NPU `D-13 v2` 硬件二层卸载与 `zte-pon-tools`
- [yuhuan417/nokia-xg040g-mf-ponwrt](https://github.com/yuhuan417/nokia-xg040g-mf-ponwrt) — 同拓扑 Nokia XG-040G-MF (PonWrt / AN7583) 参考实现

## License

[GPL-2.0-only](LICENSE)
