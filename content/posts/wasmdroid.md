---
date: "2026-12-23"
type: blog
tags:
  - Android
  - WebAssembly
  - 模拟器
  - 开源
  - LineageOS
title: "把整个Android塞进浏览器标签页"
description: "Android 15/16/17 在浏览器标签页里直接运行：真 Linux 内核编译成 WebAssembly，约 2.6 秒开机，能装 APK、开 root 终端、连 adb，不用装模拟器。"
categories:
  - 工具推荐
image: "https://bing.ee123.net/img/rand?seed=wasmdroid"
---

想在一台电脑上临时试试某个 APK，常规操作是装一个 Android 模拟器：安装包动辄几个 GB，开机等半分钟，风扇起飞，测完还得惦记着卸载干净。我最近在 GitHub 上挖到一个更野的方案——**wasmdroid**（⭐2.4k），它把完整的 Android 15、16、17（对应 LineageOS 22.2/23.2/24）塞进了一个浏览器标签页：打开网页按下 Start，大约 2.6 秒后，一部能点、能装应用、能上网的 Android 手机就出现在屏幕上。

项目地址：[github.com/Aditya1404Sal/wasmdroid](https://github.com/Aditya1404Sal/wasmdroid)（在线体验：[wasmdroid.dev](https://wasmdroid.dev)）

仓库 12 月 6 日才创建，半个月拿下 2.4k star，MIT 协议。它不是套壳的"云手机"，也不是拿截图糊弄人的演示页——标签页里跑的是一套真系统。

![浏览器里的 Android 主屏，控制面板在旁边](https://i.ibb.co/LzMrvf80/760037fe5660.png)

## 🚀 真 Linux 内核编译成了 WebAssembly

先说它是怎么做到的。官方说法是"real Linux kernel compiled to WebAssembly"，说简单点：不是在浏览器里模拟 Android 的界面，而是把 Linux 内核本体编译成 WebAssembly 跑起来，再让 LineageOS 的 arm64 代码跑在这个内核之上的 arm64 模拟器里，JIT 实时翻译成 WASM 指令，4 核或 8 核由你选。图形这块，Android 用 OpenGL ES 作画，经 Mesa 的 virgl 驱动转交给同样编译成 WASM 的 virglrenderer，最终重放到浏览器的 WebGL2 上。

开机快是因为取巧：页面恢复的是一台已经启动完的手机的内存快照，冷启动其实要一分钟左右。首次打开会下载快照加上系统镜像的前段（合计约 400MB，镜像本体 750～850MB），剩下的在启动后边用边流式加载，全部存进浏览器的 OPFS 存储并做 SHA-256 校验——所以第二次访问什么都不用再下，直接秒开。

Root 终端也顺手开了，`uname -a` 能看到内核版本、arm64-v8a 和 CPU 数量，证明跑的确实是完整的系统而不是网页动画：

![root 终端：uname -a 显示 Android 17、arm64-v8a 和 4 颗 CPU](https://i.ibb.co/YMzWTTK/a1fb42a29b9a.png)

## 📱 装应用、传文件都不含糊

应用这块走的是正规路线：系统内置 microG，可以直接登录 Google 账号，用 Aurora Store 从 Play 商店装应用；自己的 APK 就更简单了，把 `.apk` 拖进页面即可，`.apks`、`.xapk`、`.apkm` 这种拆分格式也认，`.xapk` 的游戏会连数据包一起装进去。

![应用抽屉，自带 Fossify 全家桶、Fennec 浏览器等 F-Droid 应用](https://i.ibb.co/Mk6ypyc6/22907b62647b.png)

![Aurora Store 匿名登录后的商店首页](https://i.ibb.co/mr2sHzFd/19bb898a4f55.png)

文件进出有两个方向：Add files 把电脑里的文件送进手机的 Download 目录（宽屏时直接往手机旁的传送门里拖），Get files 反向导出，单文件或者整个文件夹打包成 `.zip`，一次最多 1GB。旁边的 Terminal 是 root 终端，想折腾系统层的东西不用再想办法提权。

## 🌐 能上网，adb 也能连

手机里的网络走 Wisp 协议（TCP 和 UDP 打包进一条 WebSocket）。默认用官方中继，服务器在芬兰，过一次人机验证就能用，但限制也明白写着：只放行 TCP 的 web 端口，每个访客最高 3MB/s。

想要全速和 UDP，就自建中继——在终端里跑一条命令（`curl -fsSL https://wasmdroid.dev/relay.sh | sh`），它拉一个带 SHA-256 校验的小程序跑在 127.0.0.1，手机的流量就改走你自己的网络，不限速，UDP 也通。开上 Allow adb 之后，同一台电脑直接 `adb connect 127.0.0.1:15555`，Android Studio 能把它当真机调试。

调试面板比想象中全：应用的崩溃日志实时滚动、单个应用的实时日志，还能改手机的屏幕、语言、时区、位置，甚至模拟网络速度（4G、3G、龟速、断网）——测弱网环境的同学会喜欢这个。一键导出能把手机配置、崩溃和日志打成一个文本文件，且不含任何 ID 和密钥。

## 🧠 多开、存档，手机还能发给朋友

几个玩法值得单独说：

- **多开**：一个标签页一台手机，最多 8 台，还可以是同一个 Android 版本。同一浏览器里的手机共享一张虚拟局域网（10.0.2.15、10.0.2.16……），联机游戏和附近设备搜索都能玩
- **存档**：每台手机有名字、有保存时间，随时存进浏览器；也能下载成单个文件，拷到另一台电脑继续跑，登录态都在
- **分享（Beta）**：按下 Share 把链接发给对方，双方口头核对两个校验词后，整台手机经 WebRTC 加密直传，对方不用先下载镜像，拿到的是你当前的完整状态
- **独立身份**：每台新手机的 Android ID 都是新的，不是所有访客共用一个设备指纹

## ⚠️ 上手前知道的几件事

浏览器支持 Chrome、Edge、Firefox、Opera 桌面版和安卓版 Chrome，页面检测的是 JSPI 和 WebGL2 这两个能力而不是浏览器名字；Brave 用户要把本站 Shields 关掉。Safari 和 iOS 暂时不行。内存方面每台手机固定吃 2GB，浏览器自身开销另算，8 开党先看看自己内存条。只能跑 arm64 应用，x86 专用的 APK 不行；Windows 版中继脚本作者明说还没在真机上测过。另外不想用它家中继的话，也可以完全本地部署：Node.js 22+、约 1.4GB 磁盘，`node local/run.mjs` 起一个只含 Android 17 的本地站，流量走自己的网络。

## 写在最后

它不是又一个云手机——云手机的 Android 跑在别人服务器上，按小时收费，关掉就没了；wasmdroid 的 Android 跑在你自己的标签页里，数据落在本地浏览器，关机是"暂停"，回来接着跑。我的用法很明确：临时验 APK、试新应用、演示 demo，它比装一个模拟器省事得多；但要当日用机就算了，2GB 内存和浏览器沙箱撑不起这个期待。动手成本是零：打开 wasmdroid.dev，按一次 Start。
