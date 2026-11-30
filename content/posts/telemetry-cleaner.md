---
date: "2026-11-30"
type: blog
tags:
  - 安卓
  - 隐私
  - 遥测
  - Shizuku
  - 开源
title: "没有图标的预装遥测，能卸了"
description: "国产 ROM 里没有图标的运营商遥测组件，用 Shizuku 免 root 检测、卸载和恢复；附 14 个内置包名、真机采集字段与社区风险反馈。"
categories:
  - 工具推荐
image: "https://bing.ee123.net/img/rand?seed=telemetry-cleaner"
---

手机里有一类 App：桌面没有图标，设置里找不到入口，应用列表翻到底才看见一个陌生名字；它开机自启、定时唤醒，权限默认给满，你想卸载还会被系统拦一句「系统应用，无法卸载」。我是在查一台 OPPO 的后台唤醒记录时注意到 `com.mobiletools.systemhelper` 的，顺着把权限和上报字段翻了一遍，才发现这不是个例。

后来刷到 **TelemetryCleaner**（⭐4.5k）。项目 11 月 11 日建仓，半个多月涨到 4.5k star，最新 v1.6；干的事很专一：把国产 ROM 预置的运营商遥测组件找出来，用 Shizuku / Dhizuku / Root 三种通道卸掉，还能恢复。

项目地址：https://github.com/Eynnzerr/TelemetryCleaner

## 🎯 清的不是广告，是运营商的数据管道

这和之前写过的去广告工具不是一条路。去广告工具拨的是系统里的广告开关，这个直接盯着「终端管理」组件——SystemHelper、RegService、CTAutoRegist 这些名字，功能说明写的是入网注册、网络运维，实际权限里躺着定位、电话状态、应用列表和使用统计。

内置清单 14 个包，按厂商和运营商分：

| 厂商 | 运营商 | 包名 |
| --- | --- | --- |
| 跨厂商 | 联通 | `com.mobiletools.systemhelper` |
| OPPO / 一加 / realme | 电信 | `com.oppo.ctautoregist` |
| OPPO / 一加 / realme | 移动 | `com.coloros.regservice` |
| 小米 / Redmi / POCO | 电信 | `com.xiaomi.registration` |
| 小米 / Redmi / POCO | 移动 | `com.miui.dmregservice` |
| vivo | 移动 / 电信 | `com.vivo.devicereg` |
| 华为及旧荣耀 | 电信（数据） | `com.huawei.android.UEInfoCheck` |
| 华为及旧荣耀 | 电信（短信） | `com.huawei.android.AutoRegSms` |
| 华为 | 移动 | `com.huawei.regservice` |
| 荣耀 | 电信（数据） | `com.hihonor.android.UEInfoCheck` |
| 荣耀 | 电信（短信） | `com.hihonor.android.AutoRegSms` |
| 荣耀 | 移动 | `com.hihonor.regservice` |
| 魅族 / Flyme | 移动 | `com.meizu.regservice` |
| 初代红魔 | 电信 | `cn.nubia.register` |

![组件检查清单按厂商列出包名](https://i.ibb.co/9ksD7bs2/26c4ef80b9f6.png)

清单之外还能手动输入包名做测试，内置了系统核心包保护名单，防止一顺手把不该动的包也勾上。

## 🔍 为什么普通卸载动不了

这些组件不是普通应用：平台签名、`coreApp` 身份，有的直接跑在 `android.uid.phone` 电话进程里，运行时权限由系统默认授予。用 `pm uninstall` 走命令层，常见两种拦截：`DELETE_FAILED_USER_RESTRICTED`，以及 `only root can delete system app for a particular user`。

TelemetryCleaner 的做法是绕开命令层：Shizuku 以 shell 身份拿到 Binder 代理，直接调系统包管理服务的 `IPackageManager`，再回读包状态确认结果；遇到 Android 17 这类连 Binder 也拦的 ROM，用 `app_process` 调 `deletePackageAsUser` 再试一次。v1.6 又加了 Dhizuku 通道：设备所有者身份进入 PMS 时切换为 UID 1000 并带上 `DELETE_SYSTEM_APP`，专门对付 Shizuku 被拦的受保护组件。

![主页显示 Shizuku 连接状态和检出的运营商组件](https://i.ibb.co/j9rrf03R/0ecd9f574f44.png)

作者在未 Root 的 ColorOS 16 真机上，用这条 Dhizuku 路径把受保护的 `com.oplus.olc` 卸载并恢复成功——这也是 v1.6 最实在的更新。

## 🛠 三种权限来源，按折腾程度选

| 方式 | 身份 / 前提 | 适合谁 |
| --- | --- | --- |
| Shizuku | shell（UID 2000），Android 11+ 可用无线调试启动，不用 root | 大多数只想清一遍的人 |
| Dhizuku 增强 | 设备所有者，只处理主空间（用户 0），设置里手动开启 | Shizuku 被 ROM 拦截的机型 |
| Root | UID 0，KernelSU / Magisk 授权即可 | 已 root、想省事的用户 |

操作上分「卸载」和「仅冻结」：卸载会清掉该空间里的组件数据，恢复靠系统保留的 APK；冻结只停用、不清数据，适合还没想好要不要彻底删的组件。自动清理默认关闭，开启后按周期检查所选空间，只处理自动清理名单里的包；Root 模式在重启后要回首页重新连接才会继续。

## 📊 真机上到底采了什么

这部分不是靠猜。作者和贡献者把几个包拆开，连本地数据库都翻了出来：

- **OPPO 的 SystemHelper**：Manifest 声明 17 项权限，定位、电话状态、应用列表、使用统计、开机自启一应俱全；信号采样里同时有经纬度、海拔、IMEI/IMSI/ICCID、基站标识和 RSRP/RSRQ/SINR，应用统计按包名汇总前台时长和蜂窝/Wi-Fi 流量。上报地址是 `http://dm.wo.com.cn:18080/register`，JSON 加密，但 HTTP 请求元数据是明文。
- **vivo 的 `com.vivo.devicereg`**：40 项权限、665 个类，一个周期内本地落库 562 条应用记录，其中 100 条有前台使用时长、65 条有启动次数；心跳 1 天一次，应用列表 7 天一轮，数据留存 15 天。
- **华为的 RegService**：290 个类、385 KB dex，还带 `patch.jar` 动态加载——服务端下发的补丁可以整体替换业务实现，静态反编译看到的采集范围不等于上限。上报域名是 `a.fxltsbl.com` 这一组。

![SystemHelper 权限页展示声明权限与主空间授权状态](https://i.ibb.co/ZppSZcPx/f192be5328db.png)

WiSec 2023 的流量测量也在部分国行样机上看到运营商组件上报数据，其中小米和 ColorOS 样本里的中国移动组件上报了已安装软件列表——和个人拆包的结果能对上。

社区实测则把另一面摊开了：vivo 的 `com.vivo.devicereg` 在 21 份样本里被 PMS 保护名单拦住，Android 11–17 全是「用户受限」或「需 Root」，纯 Shizuku 没辙；三星 One UI 9 早期版本扫描会触发系统 Watchdog 重启，v1.5 修了扫描阶段的解析问题；realme 有一例卸载移动组件后反馈流量变卡，改用 Root 停用恢复正常。至于「卸载后通话录音失效」的说法，vivo X200 Ultra 的 Root 实测没有复现，反编译也没找到录音相关调用，更像是误删了别的组件。

## ⚠️ 动手前想清楚三件事

第一，卸载是按空间执行的。主空间、应用分身、安全文件夹各算各的，清完一个空间不代表其他空间也干净，要分别扫描勾选。

第二，恢复依赖系统保留的 APK。少数组件没有留存安装包，App 会提示「卸载不可恢复」；这种包一旦卸掉，只能等系统更新或刷回固件。

第三，工具作者自己也留了边界说明：运营商为入网、自注册和网络运维确实有采集需求，项目仅供了解系统包管理机制，卸载属于个人选择，风险自担。受保护组件、冷门厂商机型，建议先冻结观察一两天，确认通话、短信、流量、支付都正常，再决定要不要卸载。

## 🚀 上手就三步

1. 从 Releases 下 APK，v1.6 安装包 6.2 MB，Android 10 以上可装；
2. 装好 Shizuku，用无线调试或 ADB 启动服务，回 App 授权（Android 11+ 不用连电脑）；
3. 扫描后选空间，先看权限再批量卸载；不确定的包用「仅冻结」，出问题在同一页恢复。

我的判断是：它不解决「广告烦」，解决的是「谁在后台读你」。只想去广告，之前那套 android-ad-cleaner 更合适；如果你在意的是应用列表、位置和流量被运营商组件按周期打包上传，这个工具值得装一次——先扫一遍清单里有没有你的机型，再决定动不动手，别一上来就全选。
