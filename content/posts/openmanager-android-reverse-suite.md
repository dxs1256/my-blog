---
date: "2026-12-29"
type: blog
tags:
  - Android
  - 开源
  - APK
  - 文件管理
title: "MT管理器开源平替，Rust 引擎加持"
description: "OpenManager：GPL-3.0 开源的安卓双栏管理器+逆向套件，Rust 引擎解压、DEX/Smali 直接编辑、AntiSplit 合并拆分包、插件商店内置 Python 终端，免 root 免费无广告，v3.8.31 今日更新。"
categories:
  - 工具推荐
image: "https://bing.ee123.net/img/rand?seed=openmanager-android-reverse-suite"
---

在手机上爆改安装包这种事，过去绕不开 MT 管理器——好用是真好用，收费也是真收费。前几天又刷到一个同赛道的新面孔 **OpenManager**（⭐392），十月底才创建，两个月冲到 392 星，最新版 v3.8.31 就是我写这篇的当天发布的，一天一个版本的节奏。同样是双栏布局、同样能把 APK 拆开改好再装回去，完全开源免费，底子还挺特别：解压引擎这类底层模块用 Rust 写，主打一个快和稳。

项目地址：https://github.com/uamo11/OpenManager

![双面板文件列表：左右分栏，中间分隔条可拖动](https://i.ibb.co/BHxVXJK2/04f7013176d5.png)

## 🗂 文件管理这一半，先立住脚

打开就是左右分栏的文件列表：左栏放来源、右栏放目标，选中就复制移动，两边的排序、历史和书签各自独立，中间分隔条能拖动、点一下复位。这套布局用惯 MT 的人零学习成本。

文件能力比多数"平替"扎实：

- **压缩包当文件夹逛**：ZIP、7z、RAR、APK 不用先解压直接点进去，套娃压缩包也能一层层往下开，分卷包 .7z.001、.part1.rar 都认
- **解压走自研 Rust 引擎**：多线程并行，还顺带拦截路径穿越攻击
- **搜索能打**：支持通配符和正则，能搜文件内文字，也能查找重复文件
- **内置查看器**：PDF、EPUB、Word、4K 视频、SQLite 数据库都能直接打开

编辑器也给了全家桶：39 种语言语法高亮，正则查找替换，大文件分段读取，保存时自动留一份 .bak 后路。

![内置代码编辑器，39 种语言语法高亮](https://i.ibb.co/8nxFVbWH/d8462cfb7b0d.png)

## 🛠 改 APK 不用连电脑，这条链路是完整的

真正跟普通文件管理器拉开差距的，是它把逆向工具直接挂在了文件上。点开一个 APK，包名、版本号、体积、权限、签名方案、是否加固、目标 SDK、UID 一次列全——签名是 V1 还是 V1+V2+V3 一眼能分清。

选中 APK 点「功能」，工具菜单直接弹出来：Apktool 反编译、反编译为 Java、ARSC 翻译模式、AntiSplit 合并拆分包、签名、生成 KeyStore、校验签名、提取、优化对齐。签名支持 V1/V2/V3，密钥能生成 JKS、BKS、PK8 三种格式。只想改个名称、包名或图标的话，连反编译都不用走，快速编辑直接改。

代码这层也能动：点开 classes.dex 有 DEX 编辑器+、反编译为 Java、转 JAR、字符串池编辑器、十六进制编辑器几个入口。编辑器能同时开多个 dex，按包、类、方法、字符串逐层浏览，也能直接改 Smali——在七千多条字符串里搜关键字，结果是秒出的。

![APK 信息页，签名方案与加固状态一目了然](https://i.ibb.co/j985wtcP/1654ac47c4b7.png)

第一次用"反编译为 Java"会提示下载 Java tools 插件，需要 Android 7 以上，不是坏了，等它装完就好。

## 🧩 插件商店和终端，野心不止于改包

侧边菜单里藏着个终端：多会话、扩展按键，内置 Python 3，grep、find、tar、zstd、xxd 这些命令开箱即用，不用另装 Termux。

「插件与主题」商店更像把整个工具箱搬了进来：Alpine、Ubuntu 26.04、FFmpeg、yt-dlp、rclone 云盘、OCR、Il2Cpp Dumper，甚至有个 MCP server，能让桌面上的 AI 助手直接调用手机里的工具。插件装前列出权限和占用空间，每个安装包带 SHA-256 校验，带程序的插件不需要 root。

![插件商店，从 FFmpeg 到 MCP server 都能装](https://i.ibb.co/JY65088/1fd06a154f91.png)

安全这层也想得细：删东西、写系统分区前，Dead Man 和 DFRoot 会先警告甚至直接拦下，脚本里同样生效。网络方面 SFTP、FTP、SMB、WebDAV 都能挂载成文件夹，同一 Wi-Fi 下电脑用浏览器就能访问手机，一根 OTG 线连另一部手机还能直接跑 ADB 和 fastboot。

## 🤔 同是 MT 平替，和 MP Manager 怎么看

写这篇时我想起八天前刚聊过的 MP Manager，同赛道、同为 GPL-3.0、同样双栏。两张牌各有打法：

| 维度 | OpenManager | MP Manager |
|------|-------------|------------|
| 技术底子 | Kotlin + Rust 引擎 | Kotlin |
| 独门功能 | AntiSplit 合并拆分包、ARSC 翻译带词典、保险库加密 | LSPatch 集成、加固脱壳、native patch |
| 插件生态 | 内置商店（Ubuntu/FFmpeg/yt-dlp/MCP） | 无商店 |
| 终端 | 内置 Python 3 + 常用命令 | 终端模拟器 |
| 防呆设计 | Dead Man/DFRoot 误删拦截 | — |
| 星标 | 392（10 月底创建，涨得快） | 1000+（半年积累） |

我的看法：玩机深度党（脱壳、LSPatch 那一套）MP Manager 仍然更狠；要底层扎实、防误删和插件生态的，OpenManager 这两个月的新项目更值得盯——它更新是真的勤，1120 次提交、今天还在发版。

## 📲 装一个

去 GitHub 的 Releases 页下载 APK，第一次打开给上文件访问权限就行。不 root 也能用绝大部分功能；想动 Android/data、卸预装应用，借 Shizuku（免 root 拿 ADB 权限）或 root 解锁。更新走应用内「设置 → 检查更新」，或者用 Obtainium 订阅仓库自动跟新版本。它默认不联网，只有检查更新、插件商店这些动作会用网络，介意的话检查更新可以直接关掉。

![在 classes.dex 里搜索字符串，秒出结果](https://i.ibb.co/schXsDD/3c61d609edf3.gif)
