---
date: "2026-12-07"
type: blog
tags:
  - AI
  - 安全
  - 开源
  - 前端
title: "给大模型破甲的客户端，拆开看"
description: "DeepSeek 官方聊天前端的非官方 fork，把越狱模式、提示词注入、三个浏览器虚拟机和 SillyTavern 酒馆塞进一个 200 星项目。不谈怎么用，谈它怎么绕过限制，以及这类工具的真实代价。"
categories:
  - 资讯与杂谈
image: "https://bing.ee123.net/img/rand?seed=chat-demo-unrestricted"
---

DeepSeek 官方那个 chat-demo 前端，被人 fork 之后一路改到 2.7.45，GitHub 上攒了 201 星、65 个 fork。项目叫 **chat-demo-unrestricted**，定位很直白：无限制的 DeepSeek Chat，加上网页里的 Harness 和 SillyTavern 酒馆，全部跑在浏览器里，没有代理、没有中转，API Key 和对话只存在本地。

项目地址：https://github.com/xiaohuangbo/chat-demo-unrestricted

## 🧨 它把"解除限制"做成了流水线

原版 chat-demo 的限制主要在请求侧：system prompt 固定、参数不可调、拒绝后不能续写。这个 fork 把能改的都搬到设置页：越狱模式、系统提示词预设、每轮注入、中文破限文案、自定义思维链，还有 33 种扰动技术和 44 条拒绝文本匹配。说简单点，它不攻破模型，只是把发给模型的请求体重新组装了一遍。

这也解释了它的边界。项目自己在"已知限制"里写得很清楚：`safety_check` 没有"关闭"档，不传等于最低档 `low`，服务端仍有默认检查；模型判定拒绝后，前端取消不了，只能保留已经流式返回的部分；历史轮次的思维链不会回传。换句话说，前端能做的是"绕开界面层的限制"，不是"关掉服务端的对齐"。

![chat-demo-unrestricted 的品牌图：鲸鱼与带锁图标](https://i.ibb.co/9m9hJmwq/dd38e994519f.png)

## 🖥️ 三个虚拟机，才是这个项目最重的部分

越狱功能只是入口，真正占工程量的是浏览器里的三个运行环境：

| 环境 | 底座 | 能做什么 |
| --- | --- | --- |
| NanoVM Slim | 手写 WASM 内核 + 130 个 busybox 命令 | Shell、Python（Pyodide）、Node、Lua、SQLite、esbuild、tsc、Git，按需安装 |
| WebVM | CheerpX 1.4.0 | 跑真正的 x86 Debian 10，bash、gcc、Python、Node、Ruby 都有 |
| Unkernel | 编译成 WASM 的 Linux 7.x 内核 | Alpine 3.24 / Debian 13，`apk` / `apt`，80 多个开箱应用，磁盘写进 IndexedDB |

三个环境可以同时跑、自由切换，工作区挂到 `/mnt/workspace`，模型能通过 `nanovm_*`、`webvm_*`、`unkernel_*` 这些工具执行 shell、读写文件。项目还塞了一个 24 MiB 的 Go 单文件 DeepSeek Harness（DSH go）和一个 64 万行纯 Python 规则聊天机器人（PyBot），后者不需要模型权重。

这部分的技术含量，比"破甲"高得多。在浏览器里做 POSIX 子集、虚拟网络、持久磁盘，还要处理 OPFS 配额、CORS、COOP/COEP，任何一个坑都能劝退人。

![chat-demo-unrestricted 的第二张品牌图：电路板锁图标](https://i.ibb.co/mrfFhsQG/d525d20d32a1.jpg)

## 🔐 隐私承诺是真的，但只到浏览器边界

项目反复强调"没有代理、没有中转服务"：请求从浏览器直接发往 DeepSeek API，Key 存在 localStorage，对话也在本地。分享链接做了 AES-256-GCM，密钥放 URL 片段，服务端拿不到；还支持访问密码、有效期和阅后即焚。

但本地存储不等于安全。Key 是明文放在浏览器里的，任何能跑在同源页面的脚本、任何拿到设备的人都能读；APK 是 WebView 壳，本地服务固定占 18765 端口，虽然只监听 127.0.0.1 并做 token 校验，但"本地"从来不是"可信"的同义词。

![chat-demo-unrestricted 的带锁图标特写](https://i.ibb.co/tpzbjxWH/9d07d447fd46.png)

## ⚠️ 代价：账号、费用和内容风险

这类工具的风险不在代码，在使用方式：

- **服务条款**：绕过产品限制去使用 API，违反服务商条款是大概率事件，账号被封不意外。
- **费用**：自动越狱、变体赛跑、每次重试都是真实请求，项目自己提醒"会产生额外费用"；用量账本只统计聊天，实验台和赛跑不计入。
- **内容**：解除限制后模型可能输出违法或有害内容，责任在使用者；项目用 AGPL-3.0，代码开源不等于内容免责。
- **代码执行**：创造模式下 NanoVM 工具免确认，模型写错路径、删错文件、装错运行时，代价由用户承担；NanoVM 没有进程隔离，不是安全沙箱。
- **提示词注入**：项目内置"提示词注入工具"，能强制模型把正文写成工具参数再由客户端还原；同一套机制也可以被恶意网页或附件利用。

## 🏁 一句判断

chat-demo-unrestricted 不是一个"越狱脚本"，而是一个把越狱、Agent 工具、三个虚拟机和酒馆模式缝合起来的前端产品。它的护城河是交互和模板，不是不可替代的技术；服务端一次对齐更新，破甲效果就可能打折。真正值得研究的是它怎么在浏览器里塞进三个 Linux 环境，而不是那个"解除限制"的开关。要试的话，别用主力账号的 Key，别在存放重要文件的浏览器里跑创造模式。
