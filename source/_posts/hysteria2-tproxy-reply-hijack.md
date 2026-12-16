---
title: 透明代理与 hysteria2 同机踩坑记
date: 2026-06-15 17:20:00
updated: 2026-12-16 11:30:00
category: [网络与安全]
tags: [科学上网, Hysteria2, sing-box, mihomo, TPROXY, nftables, 策略路由, MikroTik]
mermaid: true
index_img: ../img/cover_hysteria2_tproxy.jpg
excerpt: "在旁路由上同时运行 mihomo 透明代理和 sing-box hysteria2 节点时，遇到了外部连不上以及游戏频繁断线两个问题。记录从 tcpdump 抓包定位到通过 nftables 独立表和 cgroup 放行解决的完整过程。"
---

最近在家里一台旁路由上折腾双用途：一边用 mihomo 跑透明代理（TPROXY）给局域网分流，一边又在同机用 sing-box 开了 hysteria2 入站，方便出门连回家用。配完之后接连遇到两个问题：

1. hysteria2 节点外部连不上，本机回环测试正常、网关端口转发也没问题，但用手机流量就是握不上手；
2. 解决连接问题之后，看网页正常，打游戏却频繁断线。

查下来两个问题的根因其实是一样的：这台机器上的透明代理把 sing-box 发出的回包和代理出站流量一并劫持了。下面记录一下排查过程，顺带理一遍这里面涉及的 Linux netfilter、fwmark 策略路由、TPROXY 和 nftables cgroup 匹配机制。

## 环境说明

先列出这次涉及的设备和服务：

- **主路由**：MikroTik CCR1072，电信（`sfp-ct`）/ 移动（`sfp-cmcc`）双线，负责把公网入站端口 DNAT 转发到内网旁路由。
- **旁路由**：Ubuntu（内核 6.8），内网 IP `10.0.0.13`，同时跑两个服务：
  - `mihomo`：以 `clash` 用户（uid `995`）运行，通过 nftables TPROXY 将流量重定向到 `:7895` 做分流。
  - `sing-box`：以 `root`（uid `0`）运行，监听多个入站端口：hysteria2 `:28585`、tuic `:45362`、vless `:52740`、vmess `:2086`、anytls `:17806`。

另外内网还有一台早先搭的纯 hysteria 服务端 `10.0.10.111`，只跑节点、没开透明代理，正好用来做对照。

## 第一个问题：hy2 节点外部连不上

### 排查现象

先确认服务状态和端口监听都没问题：

```bash
$ systemctl is-active sing-box
active
$ sudo ss -ulnp 'sport = :28585'
UNCONN 0 0 *:28585 *:* users:(("sing-box",pid=245190,fd=12))
```

在旁路由本机起一个临时 hy2 客户端连 `127.0.0.1:28585`，再走它的 SOCKS 端口 curl 测试外网，握手、认证、TLS 和代理出网全都正常，sing-box 日志里也记录了 `inbound connection from 127.0.0.1`。

但一换到手机移动网络从公网连进来就超时，sing-box 日志里一条外部连接记录都没有。本机通、外部没反应，问题只可能出在入站没到或者回包没出去，直接抓包看。

### 抓包定位：回包进了 `lo`

```bash
$ sudo tcpdump -ni any udp port 28585
```

抓到的结果很直观：

```text
ens160 In   <client>.17840 > 10.0.0.13.28585: UDP, length 1200   # 客户端请求已到达
lo     In   10.0.0.13.28585 > <client>.17840: UDP, length 1280   # 服务端回包进了 lo
lo     In   10.0.0.13.28585 > <client>.17840: UDP, length 688
...
```

从抓包可以看到，外部客户端的 QUIC Initial 包确实经网关 DNAT 到了 `ens160`，但 sing-box 发出的握手响应没有从 `ens160` 出去，反而出现在 `lo` 口的 `In` 方向上。回包没发回客户端，QUIC 握手自然卡死，sing-box 也就不会记下建立成功的连接日志。

### 相关原理：netfilter、fwmark 与 TPROXY

要看懂回包为什么会拐进 `lo`，需要把透明代理在 Linux 内核里的链路理顺。

#### 1. netfilter 钩子位置

数据包进出内核会经过几个固定钩子点，nftables 规则挂在这些点上：

```text
  NIC rx ──► prerouting ──► [ routing decision ]
                                   │
                   ┌───────────────┴───────────────┐
              for this host                     to forward
                   │                                 │
                 input                               │
                   │                                 │
             local process                           │
                   │                                 │
                 output                              │
          (replies & egress start here)              │
                   │                                 │
                   └───────────────┬─────────────────┘
                                   ▼
                             postrouting ──► NIC tx
```

- `prerouting`：所有进入网卡的包最先经过这里，透明代理拦截局域网转发流量就是挂在这个点。
- `output`：本机进程发出的包经过这里。无论是 sing-box 给客户端的握手回包，还是它替客户端访问目标网站的出站连接，都属于本机发出，都会经过 `output`。

同一钩子上可以挂多条 base chain，按 `priority` 从小到大执行。另外，`type route` 类型的 `output` 链有个特性：只要规则修改了包的 `fwmark` 或目的地址，内核就会触发重新路由（reroute）。

#### 2. 策略路由与多路由表

Linux 不止有默认的 `main` 路由表，还可以通过 `ip rule` 按源地址、入接口或 `fwmark` 等条件指定查询哪张路由表：

```bash
$ ip rule
0:      from all lookup local
100:    from all fwmark 0x1 lookup 100      # 带 mark 0x1 的包改查表 100
32766:  from all lookup main
```

#### 3. mihomo 如何通过 `fwmark` + `dev lo` 接管本机流量

看表 100 的内容：

```bash
$ ip route show table 100
local default dev lo scope host        # 当作本机流量交给 lo 口
```

`local default dev lo` 会让内核把命中这条路由的包当作发往本机的流量，从 `lo` 口收进协议栈，这样监听在 `:7895` 的 TPROXY socket 就能把这些包接住。

所以 mihomo 的透明代理实际上分两条路处理流量：

- 局域网其他设备的转发流量：在 `prerouting` 直接 `tproxy to :7895`；
- 旁路由本机发出的流量：在 `output` 打上 `mark 0x1` → 命中 `ip rule 100` → 查表 100 → 路由到 `dev lo` → 被 TPROXY 接走。

简化后的 mihomo `output` 链大致如下：

```text
table inet mihomo_tproxy_local {
    chain output {
        type route hook output priority mangle; policy accept;
        meta skuid 995 ... return                                          # 1. mihomo 自己（uid 995）放行，防止回环
        ip daddr { 10.0.0.0/8, 127.0.0.0/8, 192.168.0.0/16, ... } return   # 2. 私网和回环地址放行
        meta l4proto { tcp, udp } ... meta mark set 0x00000001             # 3. 其余 TCP/UDP 全部打 mark 0x1
    }
}
```

#### 4. socket 匹配（uid / cgroup）

上面第 1 条 `meta skuid 995 return` 用的是 nftables 的 socket 匹配能力：内核在 `output` 阶段可以反查数据包所属的本地 socket，拿到它的属主 uid 或 cgroup。mihomo 靠 `skuid 995` 给自己放行，后面修第二个问题也会用到类似的 cgroup 匹配。

### 回包被劫持的原因

对照上面的 `output` 链规则就能看明白：放行名单里只有 `uid 995`（mihomo 自己）和私网/回环目的地址。

sing-box 是以 `root`（uid `0`）跑的，它回给公网客户端的 UDP 包既不是 uid `995`，目标也不是私网 IP，结果落进了第 3 条，被打上 `mark 0x1`，接着按表 100 拐进 `lo` 被 mihomo 吞掉了：

```mermaid
flowchart LR
  C["external client"] -->|udp 28586| R["MikroTik gateway"]
  R -->|DNAT to 28585| B["sing-box hy2"]
  B -->|reply to public IP| M["output sets mark 0x1"]
  M -->|ip rule hits table 100| L["reroute to dev lo"]
  L -->|swallowed by tproxy| MH["mihomo 7895"]
  MH -.->|QUIC reply lost| X(("connect fails"))
```

这也顺带解释了为什么本机测试 `127.0.0.1:28585` 能通：目标地址是回环网段，正好命中第 2 条被豁免了，没有触发打标。

### 解决方法一：新建独立 nft 表清零回包 mark

为了不改动 mihomo 自动维护的规则，也避免影响局域网透明代理，这里单独建一张 `hy2fix` 表，同样挂在 `output` 上，把优先级设在 mihomo 之后（`mangle + 10`）。利用 `type route` 修改 mark 后会重新路由的特性，把 sing-box 各入站端口发出的回包 `mark` 清零：

```bash
table inet hy2fix {
    chain out {
        type route hook output priority mangle + 10; policy accept;
        udp sport { 28585, 10443, 45362 } meta mark set 0x00000000
        tcp sport { 52740, 2086, 17806 } meta mark set 0x00000000
    }
}
```

清零后回包不再匹配 `ip rule 100`，重新查 `main` 表从 `ens160` 正常发回网关。改完后再次抓包，回包接口变成了 `ens160 Out`，手机端顺利连上。

这条规则只影响源端口为指定服务端口的本机出站包，不涉及 `prerouting` 的局域网转发流量。

## 第二个问题：连上后游戏频繁断线

节点能连上以后，正常刷网页、看 YouTube 都没问题，但玩部落冲突时隔一会儿就断线。换回之前那台纯 hysteria 机器 `10.0.10.111` 测试则完全正常。

### 抓包定位：游戏出站被二次代理

先看 sing-box 侧收到的目标连接：

```text
hy2-sb: inbound connection to game.clashofclans.com:9339
hy2-sb: inbound connection to clashofclans.inbox.supercell.com:443
hy2-sb: inbound connection to www.reddit.com:443
```

再去抓 `lo` 口，能看到发往亚洲/台湾游戏服务器方向出现了大量 TCP RST：

```text
10.0.0.13.35068 > 119.147.126.235.443: Flags [R]
10.0.0.13.49044 > 211.75.210.74.443:  Flags [R]   # 台湾 HiNet
...
```

用 `ip route get` 验证一下带不带 mark 的路由差异：

```bash
$ ip route get 8.8.8.8 mark 0x1
local 8.8.8.8 dev lo table 100 ...      # 带 mark，进 lo 交给 mihomo
$ ip route get 8.8.8.8
8.8.8.8 via 10.0.0.1 dev ens160 ...     # 不带 mark，走主路由直连
```

### 原因分析

根因和第一个问题一致，只是发生在代理出站方向。

sing-box 收到客户端请求后，向目标网站发起出站连接时使用的是随机高位源端口，不在前面 `hy2fix` 的 `sport` 列表里；而进程依然是 `root`，目标也是公网地址，于是这些出站包又在 `output` 被 mihomo 打上 `mark 0x1`，转进 `lo` 再套了一层旁路由的分流规则：

```yaml
# mihomo 分流规则片段
- DOMAIN-SUFFIX,clashofclans.com,Game     # 游戏走 Game 代理组
- DOMAIN-SUFFIX,supercell.com,Game
- MATCH,国外                               # 其余走海外节点
```

实际链路就变成了双重代理：

| 目标流量 | mihomo 命中规则 | 实际转发路径 | 表现 |
| --- | --- | --- | --- |
| Reddit / Google | `国外` 代理组 | client → hy2 → sing-box → mihomo → 海外节点 → 目标站 | 网页延迟不敏感，可用 |
| `game.clashofclans.com:9339` | `Game` 代理组 | client → hy2 → sing-box → mihomo → 海外节点 → 台湾游戏服 | 长连接高抖动，频繁 RST 断线 |

对比纯节点机器 `10.0.10.111`，那里没有透明代理，sing-box 出站直接走宽带出去，所以游戏稳定。

### 解决方法二：按 cgroup 放行 sing-box 全部流量

因为代理出站端口是随机的，按 `sport` 匹配覆盖不到，这里改用 systemd 的 cgroup 来按服务整体放行。

`sing-box` 由 systemd 管理，它的所有 socket 都属于 `system.slice/sing-box.service`。在原来的 `hy2fix` 表里补一条 `socket cgroupv2` 规则：

```bash
table inet hy2fix {
    chain out {
        type route hook output priority mangle + 10; policy accept;
        # 入站回包按固定源端口清 mark
        udp sport { 28585, 10443, 45362 } meta mark set 0x00000000
        tcp sport { 52740, 2086, 17806 } meta mark set 0x00000000
        # sing-box 进程所有出站流量按 cgroup 清 mark，直接出网
        socket cgroupv2 level 2 "system.slice/sing-box.service" meta mark set 0x00000000
    }
}
```

加上后再次抓包，sing-box 发往公网的包全部从 `ens160 Out` 出去，不再进 `lo`，游戏断线问题消失。

> [!NOTE]
> 这样配置后，sing-box 的所有出站都会绕过 mihomo 直接走本地宽带出口，这个节点就只适合作为直连回家或游戏直连出口；需要访问海外受限站点时，在客户端分流给其他海外节点即可。

#### cgroup 规则在服务重启后失效的问题

`socket cgroupv2` 规则在加载时会把路径解析成当时的 cgroup inode ID。如果之后重启了 `sing-box.service`，systemd 会新建 cgroup，旧规则里的 ID 就不再匹配。

可以把规则写到 `/etc/hy2fix.nft`，再配一个随 `sing-box.service` 联动重启的 systemd oneshot 服务：

```ini
# /etc/systemd/system/hy2fix.service
[Unit]
Description=hy2fix - keep inbound servers off mihomo tproxy
After=network-online.target sing-box.service
Wants=network-online.target
PartOf=sing-box.service

[Service]
Type=oneshot
ExecStart=/usr/sbin/nft -f /etc/hy2fix.nft
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

执行 `systemctl enable --now hy2fix.service` 后，开机以及每次 `sing-box` 重启都会自动重新加载规则。由于使用了独立表，mihomo 重载自己的规则时也不会覆盖它。

## 总结

1. 在开启了本机 TPROXY 的机器上同时部署入站代理服务，很容易出现「服务回包或出站流量被同机透明代理劫持」的问题。如果服务进程没有加进豁免规则，回包被吞会导致握手失败，出站被吞会导致二次代理。
2. 排查入站问题时，不能只信 `127.0.0.1` 的回环测试。透明代理通常会放行回环和私网网段，本机测试正常并不代表公网回包路径也正常。
3. 遇到路由类问题直接抓包看接口最省时间，看到本该从物理网卡出去的包出现在 `lo In`，基本就能马上定位到策略路由或 TPROXY 标记。
4. 用独立 nft 表做减法比较稳妥：固定入站端口按 `sport` 兜底，随机出站端口按 `cgroupv2` 放行，再通过 `PartOf` 绑定重启，不侵入原有透明代理配置。

另外排查过程中还走过一段弯路：一开始看到 MikroTik `/ip cloud` 显示的公网 IP 和移动口拿到的地址不一致，误以为移动线变成了 CGNAT 导致入站不通。后来抓包才确认入站包其实一直正常进来了——`/ip cloud` 走的是路由器自身的出站策略路由，不能用来判断某条宽带是否具备公网入站条件。
