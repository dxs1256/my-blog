---
date: "2026-12-21"
type: blog
tags:
  - Cloudflare
  - EdgeTunnel
  - Proxy
  - Python
  - Open-source
title: "cf-node-launcher 部署"
description: "一键部署 Cloudflare Pages 节点，自动筛选住宅网络 ProxyIP，内置 31 个测速入口"
categories:
  - 工具推荐
image: "https://bing.ee123.net/img/rand?seed=cf-node-launcher"
---

我最近发现了 cf-node-launcher，一键部署 Cloudflare Pages 节点，自动筛选住宅网络 ProxyIP，内置 31 个测速入口，支持 SOCKS5、HTTP 出站，兼容 Clash、sing-box、小火箭，配置热更新无需重新部署，本地运行仅需 Python 3.9+，无需 Docker 或额外依赖。

项目地址：[github.com/0xkaka/cf-node-launcher](https://github.com/0xkaka/cf-node-launcher)（在线体验：[cf-edge-kit.pages.dev](https://cf-edge-kit.pages.dev)）

本地跑起来的首页，节点部署、订阅、测速入口都在这一个页面里：

![cf-node-launcher 本地首页](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/cf-node-launcher-home.png)

ProxyIP 筛选页，自动筛选住宅网络 IP 是它和一般 CF 节点工具拉开差距的地方：

![ProxyIP 自动筛选](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/cf-node-launcher-screener.png)

订阅输出页，生成的订阅可直接导入 Clash、sing-box、小火箭：

![订阅输出](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/cf-node-launcher-subscribe.png)

在线体验端首页，部署完成后浏览器直接打开就能用：

![在线体验首页](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/cf-node-launcher-preview-home.png)