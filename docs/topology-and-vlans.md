# 单线 `lan1` 纯二层桥接拓扑与 VLAN 规划

本文档描述 **ZTE ZXHN F7015TV3（ZWRT）** 单线三业务合一的家庭组网拓扑与 VLAN 规划，与 [`yuhuan417/nokia-xg040g-mf-ponwrt`](https://github.com/yuhuan417/nokia-xg040g-mf-ponwrt) 保持 **100% 兼容**，交换机、路由器、AP 与机顶盒无需任何改动。

## 1. 整体拓扑

```mermaid
flowchart LR
  OLT["北京联通 OLT (10G-EPON 10G/1G)<br/>3961 上网 / 3964 IPTV 单播 / 4000 组播"] -->|光纤| ONT["光猫 F7015TV3 (ZWRT)<br/>192.168.1.11 (br-lan)<br/>原生 NPU D-13 v2 硬件二层卸载"]
  ONT -->|"仅 lan1 (2.5G) 单线 Hybrid Trunk<br/>U1 (管理) + T10 (WAN) + T20 (IPTV)"| A_ONT["交换机 A 接光猫口<br/>PVID 1: U1, T10, T20"]
  ONT -.->|"lan2 / lan3 / lan4 (1G, br-lan)<br/>空置：应急直连或接独立终端<br/>严禁插回交换机 A/B"| LANDEV["应急直连 / 独立内网设备"]
  A_STB["交换机 A IPTV 口<br/>Access: U20"] --> STB["IPTV 盒子"]
  A_AP1["交换机 A AP1 口<br/>U1, T40"] --> AP1["AP1 (内网 + 访客)"]
  A_UP["交换机 A 级联口"] <-->|"Trunk: U1, T10, T40"| B8["交换机 B p8"]
  B1["B p1 Access: U10"] --> R1["路由器 p1 (纯 PPPoE)"]
  B2["B p2 Access: U1"] --> R2["路由器 p2 (LAN 192.168.1.1/24)"]
  B3["B p3 Access: U40"] --> R3["路由器 p3 (Guest 192.168.40.1/24)"]
  B4["B p4: U1, T40"] --> AP2["AP2 (内网 + 访客)"]
  B57["B p5-7 Access: U1"] --> PC["电脑"]
```

### VLAN 规划总表

| VLAN | 含义 | 网段 / 协议 | 出现范围 |
| :--- | :--- | :--- | :--- |
| **1** | 内网 LAN（含光猫/交换机/AP 管理） | `192.168.1.0/24` | 光猫 `lan1`（Untagged）及 `lan2/3/4`、交换机 A/B 内网口、AP1/AP2、路由器 p2 |
| **10** | 上网 WAN（对应联通 VLAN 3961） | 纯二层 PPPoE（零 IP，NPU `D-13 v2` 硬件转发） | 光猫 `lan1.10` ↔ 交换机 A ↔ 交换机 B ↔ 路由器 p1 |
| **20** | IPTV（对应联通 VLAN 3964 + 4000） | 纯二层 IPoE + IGMP 组播（零 IP） | 光猫 `lan1.20` ↔ 交换机 A ↔ IPTV 盒子（不进交换机 B） |
| **40** | 访客 Guest Wi-Fi | `192.168.40.0/24` | AP1 ↔ 交换机 A ↔ 交换机 B ↔ 路由器 p3 & AP2 |

---

## 2. 光猫侧网桥与接口映射

| 网桥 | 成员端口 | 协议 / 地址 | 硬件卸载与隔离策略 |
| :--- | :--- | :--- | :--- |
| `br-lan` | `lan1`、`lan2`、`lan3`、`lan4` | `static` `<ONT_MGMT_IP>/24`<br/>网关/DNS `192.168.1.1` | 物理 `lan1` 承载 Untagged VLAN 1（Tagged VLAN 10/20 由内核 802.1Q 剥离到 `lan1.10`/`lan1.20`）；独立管理 MAC；已移除 `ip6assign` 与 `ula_prefix` |
| `br-wan` | `lan1.10`、`pon.3961` | **`proto='none'`**（零 IPv4/IPv6） | 纯二层透明桥，命中 NPU `D-13 v2` Slot，全线速硬件自动改写 VLAN `10 ↔ 3961` |
| `br-iptv` | `lan1.20`、`pon.3964`、`pon.4000` | **`proto='none'`**（零 IPv4/IPv6），`igmp_snooping='1'` | `pon.3964 ↔ lan1.20` 命中 NPU `D-13 v2` Slot（硬件改写 VLAN `20 ↔ 3964`）；`pon.4000` 识别为 `mcast` 走 IGMP Snooping 软桥；`pon.3964` 与 `pon.4000` 均设 `isolated=1` + `pon_guard` 双保险 |

---

## 3. 交换机 A / B 与路由器端口规划

### 交换机 A（单线接入光猫）

| 端口角色 | 连接设备 | PVID | Untagged VLAN | Tagged VLAN | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **接光猫口** | 光猫 `lan1`（2.5G） | **1** | **1** | **10, 20** | **唯一连向光猫的网线** |
| **IPTV 口** | IPTV 盒子 | **20** | **20** | — | 移出 VLAN 1 |
| **AP1 口** | AP1 | **1** | **1** | **40** | 管理 + 内网走 1，访客走 40 |
| **级联口** | 交换机 B p8 | **1** | **1** | **10, 40** | 不带 VLAN 20 |

> **严禁双线插回交换机**：部分网管交换机启用了 Realtek RLDP 环路检测（`0x8899`）。若同时连接光猫 `lan1` 与 `lan2~4` 到交换机，光猫重启经过 U-Boot 早期阶段时端口尚未隔离，会触发环路封口。仅用 `lan1` 单线承载 `U1 + T10 + T20` 可彻底根除该问题。

### 交换机 B

| 端口 | 连接设备 | PVID | Untagged VLAN | Tagged VLAN |
| :--- | :--- | :--- | :--- | :--- |
| **1** | 路由器 p1（WAN，纯 PPPoE） | **10** | **10** | — |
| **2** | 路由器 p2（LAN `192.168.1.1/24`） | **1** | **1** | — |
| **3** | 路由器 p3（Guest `192.168.40.1/24`） | **40** | **40** | — |
| **4** | AP2 | **1** | **1** | **40** |
| **5–7** | 内网电脑 | **1** | **1** | — |
| **8** | 交换机 A 级联口 | **1** | **1** | **10, 40** |

---

## 4. 四层管理面零暴露防护

确保光猫 SSH（22）、Web（80）仅对内网 `br-lan`（VLAN 1）开放，对 PON 侧与 VLAN 10/20 彻底不可达：
1. **零地址绑定**：`pon`、`pon.3961`、`pon.3964`、`pon.4000`、`br-wan`、`br-iptv` 无任何 IPv4/IPv6 地址（含 `disable_ipv6=1`）。
2. **二层网桥隔离**：`table bridge pon_guard`（priority `-300`）在 L2 直接丢弃 PON VLAN 进出本机的所有帧及 `pon.3964 ↔ pon.4000` 转发帧。
3. **三层防火墙默认全丢**：`table inet fw4` `chain input` 默认 `policy drop`，仅放行 `lo` 与 `br-lan`；`br-wan`、`br-iptv` 跳 `drop_from_wan`；即便有裸 `pon` Untagged 帧进入 L3 也会被默认 `policy drop` 拦截。
4. **最小化服务面**：禁用 `odhcpd`，`dnsmasq` 仅绑定 `lo`，整机仅监听 22 与 80。
