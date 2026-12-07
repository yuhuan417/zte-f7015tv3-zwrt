# F7015TV3 闪存分区、TTL 刷机避坑与排障指南

## 1. F7015TV3 原厂闪存分区表（严禁套用 F7005MV3 偏移！）

实机 F7015TV3（中国电信，HW V3.0，`vid=1`，256 MiB SkyHigh SPI-NAND，128 KiB 擦除块，`U-Boot V4.3.0P1N16`）的原厂物理闪存布局如下：

| 物理区间 | 大小 | 原厂分区名 | 说明 |
| :--- | :--- | :--- | :--- |
| `0x00000000..0x00300000` | `3 MiB` | `u-boot` | **RO，严禁擦写**（含 `133s` 安全启动链与 `0x280000` U-Boot env） |
| `0x00300000..0x00500000` | `2 MiB` | `others` | **RO，严禁擦写** |
| `0x00500000..0x00900000` | **`4 MiB`** | `parameter tags` | **RO，严禁擦写**（含出厂 MAC / SN / GN28L97 光校准） |
| `0x00900000..0x00d00000` | `4 MiB` | `wlan` | 原厂 wlan（4 MiB） |
| `0x00d00000..0x01500000` | `8 MiB` | `usercfg` | 原厂 usercfg（8 MiB） |
| `0x01500000..0x01700000` | `2 MiB` | `dbus` | 原厂 dbus（2 MiB） |
| `0x01700000..0x04700000` | `48 MiB` | `kernel1` (`rootfs1`) | 原厂系统槽 1 |
| `0x04700000..0x07700000` | `48 MiB` | `kernel2` (`rootfs2`) | 原厂系统槽 2 |
| `0x07700000..0x09700000` | `32 MiB` | `framework` + `framework1` | 原厂智能网关框架 |
| `0x09700000..0x0ff00000` | `104 MiB` | `plugin_data` | 止步于 `0x0ff00000` |
| `0x0ff00000..0x10000000` | `1 MiB` | *(尾部未分配)* | SPI-NAND 硬件坏块表（BBT）保留区 |

### 与 F7005MV3 / F7015UV3b 的关键区别

- **绝不能套用 F7005MV3 的 `0x00700000`**：F7005MV3 的 `parameter tags` 只有 2 MiB（到 `0x00700000`），而 F7015TV3 是 **4 MiB（到 `0x00900000`）**。若套用 `0x00700000`，会直接擦毁 F7015TV3 后半段 `parameter tags`！
- **ZWRT 上游标准 `zte_f7015tv3` 方案（`0x00900000`）**：只读保留前 9 MiB（`u-boot` 3M + `others` 2M + `parameter tags` 4M）与尾部 1 MiB BBT，回收 `0x00900000..0x0ff00000` 作为 `16 MiB kernel @ 0x00900000` + `230 MiB ubi @ 0x01900000`。实测光校准完整存在于 `parameter tags`（`mtd2`）中，`GN28L97` 可正常自动应用校准。
- **刷机前务必备份原厂 `u-boot`（`mtd0`）、`others`（`mtd1`）、`parameter tags`（`mtd2`）**。注意一旦在 U-Boot 中执行了 `saveenv`，`mtd0` 的 `0x280000` 偏移处会被更新，因此原始 `mtd0` 备份最珍贵。

---

## 2. 家庭主路由同为 `192.168.1.1` 时的零冲突 TTL/TFTP 刷机法

如果不想改动电脑 IP，且家庭主路由正好也是 `192.168.1.1`，按以下顺序可保证**电脑零改配置、家里网络零中断**：

1. **先不插光猫网线**，通电并通过 TTL（`115200 8N1`）快速打断 `bootdelay=1` 进入 U-Boot `=>` 提示符（防止进原厂系统与主路由冲突 `192.168.1.1`）。
2. 先留档 `printenv`、`mtd list` 与 `help bootm`。
3. 电脑侧起 TFTP 服务（如 Windows `tftpd64` 或 Linux `in.tftpd --ipv4`，放行入站 **UDP 69**），假定电脑 IP 为 `192.168.1.100`，选一个局域网空闲 IP 如 `192.168.1.249` 给光猫。
4. 将光猫**千兆口（LAN2~LAN4）**接入交换机，在 U-Boot 临时设置 IP（**勿 `saveenv`**）并下载内存包：
   ```text
   setenv ipaddr 192.168.1.249
   setenv serverip 192.168.1.100
   ping 192.168.1.100
   tftpboot 0x88000000 immortalwrt-zte-zx279133-zte_f7015tv3-initramfs.itb
   ```
5. 下载完成后**先拔掉光猫网线**，再执行：
   ```text
   bootm 0x88000000#config-1
   ```
6. 串口进入内存版 OpenWrt shell 后，先改旁挂 IP 并关 DHCP，再把网线插回交换机：
   ```sh
   uci set network.lan.ipaddr='192.168.1.249'
   uci set network.lan.gateway='192.168.1.1'
   uci set dhcp.lan.ignore='1'
   uci set dhcp.lan.dhcpv6='disabled'
   uci set dhcp.lan.ra='disabled'
   uci commit
   /etc/init.d/dnsmasq stop
   /etc/init.d/odhcpd stop
   /etc/init.d/network reload
   ```
7. 在内存版里备份原厂分区后，格式化 UBI 并刷入正式固件：
   ```sh
   grep '"ubi"' /proc/mtd   # 确认方案 A 为 mtd4
   ubidetach -m 4 2>/dev/null || true
   ubiformat /dev/mtd4 -y
   sysupgrade -n /tmp/immortalwrt-zte-zx279133-zte_f7015tv3-squashfs-sysupgrade.bin
   ```
8. 重启瞬间打断进 U-Boot，保存方案 A 启动环境：
   ```text
   setenv mtdparts 'mtdparts=spi-nand0:256m@0x0(whole flash),3m@0x0(u-boot),2m@0x300000(others),4m@0x500000(parameter tags),16m@0x900000(kernel),230m@0x1900000(ubi)'
   setenv bootcmd 'mtd read kernel 0x88000000; bootm 0x88000000#config-1'
   mtd list
   saveenv
   reset
   ```

---

## 3. 常见问题与排障清单

| 现象 | 排查命令与原因 | 解决方式 |
| :--- | :--- | :--- |
| **`br-iptv` 报 `pon_port_invalid`** | `cat /sys/kernel/debug/zx279133-l2br` | 确认固件已包含 [`723-net-zx279133-l2br-pon-isolated.patch`](../patches/723-net-zx279133-l2br-pon-isolated.patch) 且是通过 `sysupgrade` 写入 `/rom`（不能只放 `/overlay`） |
| **10G-EPON 无法注册或模式不对** | `zte-ponctl status` 核对 `PON Mode` 与 `mac` | 确认 `/etc/config/pon` 为 `mode='10gepon_asym'`、`/etc/config/network` 的 `pon` device `macaddr` 为联通登记 MAC |
| **IPTV 能开机但无法换台/提示无法访问服务器** | 核对 `br-iptv` 各口 `brport` 标志、`bridge fdb show dev pon.4000` 与 `bridge -d mdb show` | 确认 `pon.4000` 为 `learning=0 isolated=1 mrouter=0` 且无动态 FDB，`pon.3964` 为 `mrouter=2 isolated=1` |
| **交换机 VLAN 误配导致经 `lan1` 失联** | — | 电脑手设静态 `192.168.1.x/24` 直插光猫空置的 **`lan2` / `lan3` / `lan4`** 任一口即可登录管理 IP；另保留 TTL 串口兜底 |
| **`sysupgrade` 后自定义脚本丢失** | `sysupgrade -l` | 确认已把 `configs/etc/sysupgrade.conf.append` 内容追加到 `/etc/sysupgrade.conf` |
