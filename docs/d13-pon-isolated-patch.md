# ZX279133 NPU `D-13 v2` 硬件二层卸载与 `BR_ISOLATED` 补丁原理解析

## 1. 背景：双 VLAN IPTV 桥的 `BR_ISOLATED` 与 `pon_port_invalid`

在北京联通 10G-EPON 场景下，IPTV 业务跨越两个 PON VLAN：
- **`pon.3964`**：IPTV 单播（认证、EPG、点播/回看、IGMP 上行报文）
- **`pon.4000`**：IPTV 直播下行组播

因为运营商 IPTV 网关在 VLAN `3964` 与 VLAN `4000` 使用同一源 MAC，且需要避免 `pon.3964` 与 `pon.4000` 在网桥 `br-iptv` 内部相互回流，最佳实践是：
- `pon.4000`：`learning=0`、`unicast_flood=0`、`multicast_flood=0`、`multicast_router=0`、`isolated=1`
- `pon.3964`：`multicast_router=2`、`isolated=1`
- `lan1.20`：`multicast_fast_leave=1`（`isolated=0`）

ZWRT 原生内核（`drivers/net/ethernet/zte/zx279133-offload-api.c`）内置了 ZX279133 NPU PPU `D-13 v2` 二层桥接硬件卸载，**原本就已经设计了对双 VLAN IPTV 的原生支持**：当同一个网桥中有一个普通 PON VLAN 子接口（`pon.3964`）和一个 `learning=0` 的组播 PON 子接口（`pon.4000`）时，驱动会把 `pon.3964 ↔ lan1.20` 装入硬件卸载 Slot，并把 `pon.4000` 登记为 `mcast_pon_ifindex` 走 CPU IGMP Snooping 软桥。

然而，原版驱动在以下 6 处对 PON 端口做了一刀切的 `BR_ISOLATED` 拒绝检查：
1. `zx279133_l2br_discover_unfiltered()`：`sl == pon_ndev` 与 `pon.<vid>` 子接口
2. `zx279133_l2br_discover_vlan_filtered()`：`sl == pon_ndev` 与 `pon.<vid>` 子接口
3. `zx279133_nppt_l2br_resolve_port()`：解析 FDB 目标端口前统一拦截 `BR_ISOLATED`
4. `zx279133_nppt_l2br_observe_skb()`：观察 FDB 源端口前统一拦截 `BR_ISOLATED`

结果是：一旦给 `pon.3964` 或 `pon.4000` 设置了 `isolated=1`，`/sys/kernel/debug/zx279133-l2br` 会报：
```text
reject[0] dev=br-iptv vf=0 br_vid=0 detail=3964 reason=pon_port_invalid
```
导致整个 `br-iptv` 退出硬件卸载。

---

## 2. 为什么在 PON 端口放行 `BR_ISOLATED` 在硬件上 100% 安全？

对照 Linux 网桥转发规则 `net/bridge/br_forward.c:should_deliver()`（只有**源端口和目的端口同时为 `BR_ISOLATED`** 时才禁止转发），可以严格验证 ZX279133 `D-13 v2` 满足三条硬件不变量：

1. **所有进入硬件 Slot 的 LAN / Wi-Fi 端口均保证 `BR_ISOLATED == 0`**
   - 在 `discover_unfiltered`、`discover_vlan_filtered`、`discover_local_*`、`resolve_port` 和 `observe_skb` 中，任何带有 `BR_ISOLATED` 的 LAN 或 Wi-Fi 端口仍然会被严格跳过，绝不会进入 `slot.lan_port_mask` 或 `wifi_vp`。
   - 因此硬件转发的 `PON (isolated=1) ↔ LAN/Wi-Fi (isolated=0)` 永远是**隔离口 ↔ 非隔离口**，完全符合 Linux 网桥语义。
2. **PPU `D-13 v2` / `D-13u` 硬件永不执行 `PON → PON` 回环转发**
   - 硬件微码出口检查（`PC 6983` 与 `D-13u PC 7917`）遇到 `PON → PON`（`iswanport`）一律上送 CPU，不会在硬件侧把 `pon.3964` 与 `pon.4000` 互转；上送 CPU 后由 Linux `br_forward.c` 原生按 `BR_ISOLATED` 阻断，并由 `nftables` `table bridge pon_guard` 提供第二道防线。
3. **组播 PON 端口（`mcast_pon_ifindex`，如 `pon.4000`）不进硬件单播转发表**
   - `pon.4000` 仅将 VID `4000` 写入 `l2br_vlans` 防止 NPU 硬件过滤器提前丢包，数据包依然由 CPU IGMP Snooping 软桥按 `mdb` 精确转发给 `lan1.20`。

因此，[`patches/723-net-zx279133-l2br-pon-isolated.patch`](../patches/723-net-zx279133-l2br-pon-isolated.patch) 仅对 PON 端口移除上述 6 处 `BR_ISOLATED` 限制、保持 LAN/Wi-Fi 端口原有检查不变，是完全忠实于 Linux 网桥语义的最小修复。

---

## 3. 重要踩坑：为什么不能只把新版 `npu.ko` 放进 `/overlay`？

虽然 `zx279133-offload-api.c` 编译在可加载模块 `/lib/modules/7.3.7/npu.ko`（`kmod-zte-npu`）中，但 ZWRT 启动日志显示：
- **`[4.8s]`（preinit）**：`kmodloader` 从 `/etc/modules-boot.d/*` 直接加载了只读 SquashFS **`/rom/lib/modules/7.3.7/npu.ko`**；
- **`[11.1s]`**：`mount_root` 才完成 `/overlay` 挂载。

因此，如果只把新版 `npu.ko` 覆盖到 `/overlay/upper/lib/modules/7.3.7/npu.ko`，冷重启后实际运行的依然是 `/rom` 里的旧版模块。正确做法是应用补丁 `723` 后编译生成 `squashfs-sysupgrade.bin`，并将自定义脚本路径写入 `/etc/sysupgrade.conf`，执行一次保留配置的在线 `sysupgrade`（约 30 秒，无需 TTL），即可将补丁版 `npu.ko` 干净写入 `/rom`。

---

## 4. 实机生效验证样本

合入补丁 `723` 并接入北京联通 10G-EPON 光纤后，实机 `/sys/kernel/debug/zx279133-l2br` 输出如下（3 座网桥全绿零 Reject）：

```text
ppu_armed=1 d13u_armed=0 vid_key_active=1 active_wan_port=6 active_count=3 pon_active_count=2 fdb_cache=23 fdb_hw=22
slot[0] mode=pon   l3=0 br=br-iptv pon=pon.3964 mcast=pon.4000 ports=lan1.20           vf=0 uni=3964 wire=3964 mc_vid=4000 lan_vid=20 fdb_sw=3  fdb_hw=3
slot[1] mode=pon   l3=0 br=br-wan  pon=pon.3961 mcast=-        ports=lan1.10           vf=0 uni=3961 wire=3961 mc_vid=0    lan_vid=10 fdb_sw=2  fdb_hw=2
slot[2] mode=local l3=1 br=br-lan  pon=-        mcast=-        ports=lan1,lan4,lan3,lan2 vf=0 ...                                     fdb_sw=18 fdb_hw=18
```
