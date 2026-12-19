---
date: "2026-12-20"
type: blog
tags:
  - "WireGuard"
  - "IPv6"
  - "免费资源"
  - "网络"
title: "五家免费 IPv6 隧道平台实测"
description: "5 家免费 IPv6 隧道平台横评 + 10 个能打开 X 的公共 DNS64 地址，附 WireGuard、v2rayN、Clash 与手机端的配置踩坑实录。"
categories:
  - 软路由与网络
image: "https://bing.ee123.net/img/rand?seed=wireguard-ipv6-tunnel-dns64"
---

家里宽带没分到 IPv6，但最近想给 VPS 和软路由配个原生 IPv6 出口，顺手把 Route64 注册了下来——当天就通了。既然开了头，索性把这周试过的 5 家免费隧道平台、10 个能打开 X 的公共 DNS64 地址，还有电脑和手机端各家客户端的填法，一起整理成这篇，省得你再挨个踩坑。

## 🌍 五家免费平台，先搞清楚怎么选

这类网站的学名是 IPv6 Tunnelbroker（隧道经纪人）：你家宽带哪怕只有纯 IPv4，也能通过 IPv4 连到它们的服务器，隧道里再分配给你一段原生 IPv6 出口。流量本身走 WireGuard 或 6in4 加密，不属于传统意义上的"代理"，更像给你的网络补了一条 IPv6 腿。

| 平台 | 流量与限速 | 支持协议 | 节点与 IP 分配 | 门槛与备注 |
| --- | --- | --- | --- | --- |
| [Route64](https://route64.org) | 无固定月流量上限；单隧道限速 200M，长期占满会触发公平限速 | WireGuard、GRE、SIT、VXLAN 等 | 日/新/美/德等 21 个机房；/64 传输段 + /56 路由段 | 德国非营利项目，免费账号 1 条配额 |
| [GetIP](https://getip.online) | 100GB/月（面板按 GiB 算约 93GB），需手动续期 | WireGuard | 台湾节点；/128 单个固定 IPv6 | 即导即用，不能改末尾数字换 IP |
| [GhostTunnel](https://tb.cushell.com) | 无固定月流量包限制 | WireGuard、SIT、GRE | 英/波/美；/64 前缀 | 免费账号最多 3 条，表单强制填客户端 IPv4 |
| [Karabro](https://karabro.se) | 无公开限额，按社区合理使用 | WireGuard、6in4、GRE | 瑞典节点；最大 /60 前缀 | 北欧小众项目，适合当备胎 |
| [HE tunnelbroker](https://tunnelbroker.net) | 不限流量 | SIT (6in4)，不支持原生 WireGuard | 全球 40+ 机房含香港日本；/64 与 /48 | 最老牌，免费 5 条，但要求本地有公网 IPv4 且能通 ICMP Ping |

![HE tunnelbroker 首页](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/he-tunnelbroker-homepage.png)

我的选法很简单：日常电脑手机用 **Route64**（多国节点，还能改后缀换 IP）加上 **GhostTunnel**（一次给 3 条配额）；要台湾低延迟就上 **GetIP**；手里有公网 IPv4 的软路由或单栈 VPS，**HE** 最稳。Karabro 欧洲节点延迟偏高，留着测试用。

![Route64 首页](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/route64-homepage.png)

## 🧩 打不开 X？锅不在隧道，在 DNS64

很多人连上隧道后第一反应是"YouTube 能开，X 和 Telegram 打不开，是不是节点废了"。不是。隧道只给你 IPv6 网络，不给你 IPv4 出口：Google、YouTube、ChatGPT 有原生 IPv6，直出就行；但 **X 和 Telegram 大部分服务器还是纯 IPv4**，流量必须有人替你"翻译"成 IPv4 发出去——干这活的就是自带 NAT64 网关的 DNS64。

这里有个隐藏坑：Cloudflare（`2606:4700:4700::64`）和 Google（`2001:4860:4860::64`）官方那组 DNS64 地址，本身并不带公共 NAT64 网关，填进免费隧道照样打不开 X，别浪费时间试。

下面这 10 个是实测能打开 X 的公共 DNS64，全在北美和欧洲，没有亚洲公共节点，所以国内连隧道的话优先试美国那几组，绕路少：

| # | 位置 | DNS 地址 | 备注 |
| --- | --- | --- | --- |
| 1 | 美国 ZTVI | `2602:fc59:b0:9e::64` | 离亚洲相对近，美西/日/台隧道先试它 |
| 2 | 美国 ZTVI 备用 | `2602:fc59:11:1::64` | 与上组互为主备 |
| 3 | 美国 nat64.net | `2a01:4ff:f0:9876::1` | 配 GhostTunnel 美国节点较顺 |
| 4 | 德国 level66 | `2001:67c:2960::64` | 开 X 稳定，Telegram 视限流情况 |
| 5 | 德国 level66 备 | `2001:67c:2960::6464` | 与第 4 组互为主备 |
| 6 | 英国 nat64.net | `2a00:1098:2c::1` | 配 GhostTunnel 英国节点 |
| 7 | 荷兰 nat64.net | `2a00:1098:2b::1` | 偶尔被 X 风控，当备选 |
| 8 | 德国 nat64.net | `2a01:4f8:c2c:123f::1` | 欧洲线路备用 |
| 9 | 芬兰 nat64.net | `2a01:4f9:c010:3f02::1` | 欧洲节点，延迟偏高 |
| 10 | 芬兰 Trex | `2001:67c:2b0::4, 2001:67c:2b0::6` | 老牌公益，两个地址是首选+备用写法 |

填法上只有一个原则：**只留一组 DNS64，最多再加一个备用**。要是同时勾着 `1.1.1.1` 这类普通 DNS，它抢先返回纯 IPv4 记录，X 就会时卡时断。

在 ip.sb 这类站点查 IP 时，明明连的是 IPv6 隧道却测出德国或英国的 IPv4 地址——那是纯 IPv4 检测接口被 NAT64 网关代发了，正常现象。公共网关大家共用，测速分低不影响你 IPv6 出口本身的纯净度。

## 💻 电脑端：三种客户端的填法

**官方 WireGuard 客户端（最推荐）**。用记事本打开后台下载的 `.conf`，做三处清理：GhostTunnel 的 `PresharedKey` 千万别删、`PostUp/PostDown` 行删掉；Route64 配置末尾那行不带 `#` 的 `ping` 删掉。整理完长这样：

```ini
[Interface]
PrivateKey = 你自己的私钥
Address = 2a06:de01:c1:a414::2/64
DNS = 2602:fc59:b0:9e::64, 2001:67c:2960::64
MTU = 1280

[Peer]
PublicKey = 平台给的公钥
AllowedIPs = ::/1, 8000::/1
Endpoint = 平台的IP或域名:端口
PersistentKeepalive = 25
```

保存后在 cmd 里跑一次 `ipconfig /flushdns` 再连。还有个极容易忽略的点：Chrome/Edge 开了"安全 DNS"的话，它会绕开 WireGuard 下发的 DNS64，表现就是 X 死活打不开——测试前先关。

**v2rayN**。新建 WireGuard 出站，把私钥/公钥/Address/Endpoint 逐项填进去，`MTU = 1280`，DNS 填上面的 DNS64。电脑版实测不需要额外改动就能直接开 Google 和 X。想让桌面 Telegram 也走这条线：设置 → 数据与存储 → 代理设置，加一个 SOCKS5，地址 `127.0.0.1`、端口 `10808`（以 v2rayN 底部状态栏为准）。

**Clash Verge / Mihomo**。网上那些老转换工具普遍漏了 Mihomo 的关键参数（节点内 `remote-dns-resolve: true`、全局 `dns.ipv6: true`、`proxy-server-nameserver`、`mtu: 1280`），转出来就是 Google 和 X 双双打不开。用修过的离线转换页（`wg-to-clash-v2.html`，本地浏览器打开、数据不出本机）生成 YAML 再导入。导入后在设置里核对三项：**系统代理开、IPv6 开、DNS 覆写关**，再到 PROXY 策略组选中 WireGuard 节点。

## 📱 手机端：显示连接成功却打不开网页的真相

手机端的问题九成出在两件事：**客户端内置 DNS 覆盖了 DNS64**，或者 **MTU 没改小**。

- **WireGuard 官方 App**：导入改好 DNS 和 `MTU = 1280` 的 conf 最省事，排查连通性也以它为准。
- **v2rayNG**：默认 VPN DNS 是 `1.1.1.1`，直接连就是"有延迟但打不开网页"。进设置 → VPN 设置，开 IPv6 和 IPv6 优先；把 VPN DNS 里的 `1.1.1.1` 和普通 Cloudflare IPv6 全删掉，填纯 IPv6 的 DNS64（不用加 `udp://` 和方括号）；节点里 MTU 确认 1280。
- **Karing**：默认 FakeIP + 普通 DoH 必炸。开 DNS 分流规则，把"代理流量解析通道"从 FakeIP 换成"走当前代理"；到服务器 → 代理流量里取消勾选两个 Google DoH（`8.8.8.8` 和 `dns.google`），手动添加一条 `udp://[2602:fc59:b0:9e::64]`（必须带 `udp://` 和方括号），然后只勾这一个；MTU 1280、Keepalive 25，断开重连。
- **Shadowrocket（小火箭）**：WireGuard 类型节点照填，MTU 1280，DNS 填 DNS64，设置 → UDP 里确认 IPv6 支持已开。
- **FlClash / Mihomo 系**：同样用上面的离线转换工具生成 YAML，工具会自动补齐 MTU 和 DNS 参数。

![GetIP 首页](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/getip-online-homepage.png)

## ❓ 四个高频疑问

**Q：家里宽带没 IPv6 也能用？** 能。这几家的 Endpoint 都是 IPv4 地址或带 IPv4 解析的域名，你用本地 IPv4 连上去，里面跑 IPv6 流量。

**Q：YouTube 快、X 慢像断流？** Google 走原生 IPv6 直出，X 要再绕去欧美公共 NAT64 网关（共享带宽，慢是必然）。同时勾了普通 DNS 的话断流更明显——只留一组 DNS64。

**Q：怎么不换国家换 IP？** Route64 和 GhostTunnel 给的是 /64 段，把 `Address` 末尾 `::2/64` 改成 `::3/64`、`::88/64` 随便改，保存重连就换；GetIP 是 /128 单地址，改了直接断网。

**Q：MTU 1280 必须加吗？** 部分宽带不加也能通，但国内 PPPoE 和 4G/5G 下默认 1420 容易分片丢包，典型症状就是握手成功、网页打不开。统一 1280，一步到位。

## 写在最后

实测下来这套组合的成本是零，体验上限却相当能打：Route64 的 200M 限速跑满不费劲，配美国 DNS64 开 X 的延迟也在可接受范围内。但有两件事要提前说清：一是公共 NAT64 网关是第三方公益服务，你访问 IPv4 网站的 DNS 查询都会经过它，敏感流量别当唯一出口；二是这类免费节点都是社区用爱发电，别拿去干重活，也别长时间打满限速——它们倒了可没有 SLA 找谁赔。

从一台纯 IPv4 的宽带，到多国原生 IPv6 出口，中间只隔一个注册表单的距离。
