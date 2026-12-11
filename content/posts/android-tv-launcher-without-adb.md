---
date: "2026-12-11"
type: blog
tags:
  - Android TV
  - 电视盒子
  - 桌面
  - Termux
  - 排障
title: "ADB 打不开，长虹电视改属性换桌面"
description: "长虹 75T50H 没有开发者选项、ADB 永远 unauthorized，网上教程第一步就走不下去。不 root 不刷机，用 Termux 改一条系统属性把默认桌面换成 Aerial，附三个误判和完整回滚方案。"
categories:
  - 影音娱乐
image: "https://bing.ee123.net/img/rand?seed=android-tv-launcher-without-adb"
---

家里这台长虹 75T50H 买回来第一周，我就想把它自带的首页换掉：开机先撞一段推荐位，首页一半版面在推会员和热播剧，想找自己装的 App 得往下按好几下。

麻烦的是这台机器把换桌面这条路封得很死。设置里翻不到开发者选项，连点「版本号」没任何反应；把 5555 端口拉起来，`adb connect` 永远卡在 `unauthorized`，电视上也不弹授权框。网上能搜到的教程基本都从 `adb shell` 开始，第一步就走不下去。

最后绕开的办法只有一条命令，不 root、不刷机、不删任何系统应用：

```sh
setprop persist.sys.default_launcher app.orchard.tv
```

换上的桌面是 **Aerial**（⭐14.5k），照 Apple TV 做的 Android TV 桌面，没有推荐流和广告，Home 键直接落到它上面，原厂桌面原封不动留在系统里。

和常见的装法不一样：那条路需要 ADB，而这台机器的 ADB 是死的，所以走的是系统属性这条线。

项目地址：https://github.com/pengchujin/aerial-tv

先把这台机器的底细和结论摆出来，后面每一步都建立在这几条上：

| 项目 | 结果 |
|---|---|
| 机型 | 长虹 75T50H |
| 固件 | `V1.00222-ZH120-BuildTime.2026.08.07` |
| 系统 | Android 12（SDK 31），HiSilicon `hisi660` / `huanglong` |
| 换上的桌面 | Aerial standard v2.28（versionCode 186） |
| 原厂桌面 | `com.changhong.system.launcher.v2`，保留未删，随时切回 |
| 需要 root | 不需要 |
| 需要 ADB | 不需要，这台机器上它也打不通 |

![Aerial 的首页：一排 App 放在玻璃底板上，没有推荐位和会员角标](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/changhong-tv-aerial-home.png)

## 🔒 三道锁，只有第三道是门

动手前得先认清厂商设了几道墙，不然很容易在错误的路上耗掉一晚上：

| 封锁 | 现象 | 应对 |
|---|---|---|
| 开发者选项被阉割 | 设置里没有这一项，连点版本号也没反应 | 完全绕开，不需要 |
| ADB 认证死锁 | adbd 能拉起、5555 端口 LISTEN，但永远 `unauthorized`，不弹授权框 | 完全绕开，不需要 |
| 桌面被系统属性写死 | 默认桌面由 `persist.sys.default_launcher` 指定，用户没有选择权 | **从这里突破** |

前两道是墙，第三道才是门。厂商用一条 `persist.` 属性把默认桌面钉死，只要这条属性可写，桌面就能换——而 Termux 恰好能写它。

## 🧰 先给电视装一个能敲命令的终端

这台电视的 USB 口位置极其难插，ADB 又是死路，所以 APK 只能走应用市场里自带的**欢视助手**推送安装。它是长虹应用商店里一个应用分发工具，能直接推送 APK。我用的是 Termux **v0.118.3（versionCode 1002，F-Droid 版）**。

一个容易忽略的坑：Termux 和后续要装的 Termux:Boot 必须**同签名来源**，F-Droid 版配 F-Droid 版。混装会直接报签名冲突，装不上。

遥控器上敲命令的痛苦程度不用多说，正确做法是开 SSH，从电脑操作。在电视的 Termux 里执行：

```sh
pkg update -y && pkg install -y openssh
passwd            # 设置登录密码
sshd              # 启动，监听 8022
whoami            # 记下用户名，比如 u0_a42
ifconfig          # 记下电视的局域网 IP
```

电脑端连过去，后面所有命令都在电脑上敲：

```bash
ssh u0_a42@192.168.1.xxx -p 8022
```

嫌每次输密码烦，就配免密。电脑上生成密钥：

```powershell
ssh-keygen -t ed25519 -f .\tv_ed25519 -N ""
```

把 `tv_ed25519.pub` 的内容写进电视的 `~/.ssh/authorized_keys`：

```sh
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo 'ssh-ed25519 AAAA...你的公钥...' > ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

再在电脑的 `~/.ssh/config` 里留一条：

```
Host tv
    HostName 192.168.1.xxx
    Port 8022
    User u0_a42
    IdentityFile C:\path\to\tv_ed25519
```

以后一条 `ssh tv` 直连，改属性、跑脚本都是几秒钟的事。

## ✅ 改之前，先用四条命令确认能改

这一步是成败关键。**先验证机制成立，再动手**，四条命令依次跑：

```sh
# 1. 属性是否存在（存在 = 这套机制成立）
/system/bin/getprop persist.sys.default_launcher
#    正常输出：com.changhong.system.launcher.v2

# 2. 后门服务是否存在（备用通道）
/system/bin/service list | grep -i ch
#    正常输出：0  ChSystemService: [com.changhong.system.interfaces.IChSystemService]

# 3. SELinux 状态（Permissive = 可直接 setprop）
/system/bin/getenforce

# 4. 测试写入能力（写一条无关属性）
/system/bin/setprop persist.sys.probe_test verify_12345
/system/bin/getprop persist.sys.probe_test     # 能读回 verify_12345 = 有写权限
/system/bin/setprop persist.sys.probe_test ""  # 清理
```

> 这里有一个**必须用全路径**的坑，我在实测里踩到两次：
>
> `service` 在 Termux 里被同名工具覆盖，裸写报 `No command service found`；`setprop` / `getprop` / `pm` / `getenforce` 在部分场景下 PATH 不含 `/system/bin`，裸写报 `command not found`。
>
> 后果很坑：检测脚本会把「有写权限」误报成「没有」，让人以为这台机器不行，直接放弃。**统一写成 `/system/bin/xxx` 最稳。**

## 🚀 装 Aerial：先备好退路，再动属性

### 下载与校验

从 Aerial 的 Releases 页拿 `aerial-standard.apk`，顺手核对哈希。我下载后算了一遍 SHA256，和发布页一致：

| 文件 | 大小 | SHA256 |
|---|---|---|
| `aerial-standard.apk`（v2.28） | 3,263,444 字节 | `ebdab93a68c1946dcad66493d9cc0ae42a28f59d07d46fa506ff475e148f2286` |

![Aerial 2.28 的 Release 页，latest 标记和 standard/lite/guard 三个 APK](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/changhong-tv-aerial-release.png)

用欢视助手推送，或者 U 盘拷进共享存储 `/storage/emulated/0/`，然后在电视的文件管理器里点开安装。

### 回滚脚本：改属性前必须准备

只改一条 `persist.` 属性，风险可控，但退路要提前写好并**实测**。在 Termux 里建 `~/.tvbackup/rollback.sh`：

```bash
#!/data/data/com.termux/files/usr/bin/bash
ORIG_LAUNCHER="com.changhong.system.launcher.v2"

echo "[0] 确认原厂桌面存在..."
if ! /system/bin/pm list packages 2>/dev/null | grep -q "$ORIG_LAUNCHER"; then
    echo "❌ 原厂桌面丢失，中止！"; exit 1
fi
echo "✅ 原厂桌面在：$ORIG_LAUNCHER"

echo "[1] 恢复默认桌面属性..."
/system/bin/setprop persist.sys.default_launcher "$ORIG_LAUNCHER"
echo "    当前值：$(/system/bin/getprop persist.sys.default_launcher)"

echo "[2] 验证 HOME 解析..."
/system/bin/pm resolve-activity --user 0 --brief \
    -a android.intent.action.MAIN \
    -c android.intent.category.HOME 2>/dev/null | tail -1

echo "✅ 回滚完成"
```

装完先跑一遍 `bash ~/.tvbackup/rollback.sh`。这时属性还是原厂值，跑它等于做一次演练，能确认脚本里的路径、权限、`pm` 调用都是通的。看到最后那行 `✅ 回滚完成`，再往下走。

### 切换与验证

```sh
/system/bin/setprop persist.sys.default_launcher app.orchard.tv
```

改完立刻验证两件事：

```sh
/system/bin/getprop persist.sys.default_launcher
# 期望：app.orchard.tv

/system/bin/pm resolve-activity --user 0 --brief \
    -a android.intent.action.MAIN -c android.intent.category.HOME
# 期望：app.orchard.tv/.MainActivity
```

然后按遥控器 Home 键。解析正确的话，Aerial 的界面会直接出来。

### 装完必须做的三件事

桌面接管成功只是第一步，下面三条不做，用两天就会退回原厂桌面：

| 事项 | 位置 | 不做的后果 |
|---|---|---|
| 允许 Aerial 后台运行 | 设置 → 应用管理 → Aerial | 切走一两秒就被系统杀掉 |
| 开启 Aerial 的桌面守护（Home Guard） | Aerial 设置里的「Home Guard / 桌面守护」 | 按返回键会落回长虹桌面 |
| 关闭长虹自带屏保 | 设置 → 显示 / 屏保 | 屏保唤醒后会接管画面 |

## ⚠️ 三个害我白忙的误判

这三条是整篇里最省时间的部分，全都真实发生过。

### 误判一：点图标「卡一下就退出来」，以为是 App 坏了

**这是桌面类应用的正常行为，不是 bug。**

Aerial 声明了 `android.intent.category.HOME`，它是 launcher，不是普通 App。没被设为默认桌面时，从应用列表点它，系统不会把它当 launcher 渲染界面，表现就是「卡一下、退回去、什么也没发生」。

正确的测试方式是：**先改属性，再按 Home 键**。改属性之前用「点图标」判断能不能用，等于自找误判。

我为此多花了两轮：先怀疑是 OEM provider 阻塞，换 lite 版验证，结果 lite 也一样「卡死」。其实两个都正常。

### 误判二：以为必须先开 ADB

**错，这台机器的 ADB 是死路，而且换桌面根本用不着。** 原因在下一节。

顺带一提，Aerial 官方的适配流程也是从 `adb connect` 开始，全部依赖 ADB；adbd 认证死锁时这条路直接断掉，只能改系统属性绕。

![Aerial 官方适配页：Home 回到旧桌面、待机后落回原桌面，都按 ADB 流程排查](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/changhong-tv-aerial-adapt.png)

### 误判三：想在 Termux 里直接把 Aerial 拉起来

**做不到。** `monkey -p app.orchard.tv 1` 会被直接杀掉：

```
Killed  (exit code 137 = 128 + 9 = SIGKILL)
```

Termux 的身份是 `uid=10042`，没有权限启动别的应用的 Activity。绕过方法就是改属性，让系统自己去拉。

## 🔍 ADB 为什么打不开

不换桌面的话这节可以跳过。想折腾的人可以看看，结论是**纯 Termux 身份下无解**。

能确认的部分：

```sh
setprop ctl.start adbd        # ⚠️ 是 adbd，不是 adbb
# 之后 init.svc.adbd = running，5555 端口 LISTEN
```

adbd 确实被拉起来了，`/apex/com.android.adbd/bin/adbd` 存在，启动参数带 `--root_seclabel=u:r:su:s0`。但连接永远停在 `failed to authenticate` / `unauthorized`。

根因是 adbd 强制 RSA 认证，需要把公钥写进 `/data/misc/adb/adb_keys`：

```sh
ls -ld /data/misc/adb
# drwxr-s--- system shell    ← 属主 system:shell，权限 02750

id
# uid=10042(u0_a42) groups=...（不含 shell 组 2000）
```

**Termux 不在 `shell` 组，写不进去**；而 `su` 也不存在（`/system/bin/su`、`/system/xbin/su`、`/sbin/su` 全没有），没有提权通道。

至于为什么连授权框都不弹：

```sh
pm list packages | grep systemui
# 空 ← com.android.systemui 整个包被厂商删了
```

授权弹窗 `UsbDebuggingActivity` 在 SystemUI 里，包被删了自然弹不出来，日志里是 `unable to start adb whitelist activity`。

试过但无效的路：

| 尝试 | 结果 |
|---|---|
| `persist.service.adb.enable=1` | 无效 |
| `service.adb.root=1` | 无效 |
| `ctl.stop/start adbd` 重启 | 无效 |
| 换多版本 platform-tools | 无效 |
| 删除重建 adbkey | 无效 |

要真正打通，只剩 TTL 串口拆机、或者改固件包刷机预置公钥——代价远高于收益，换桌面用不上。

## 🧩 setprop 还是 ChSystemService

网上流传的方案是走 Binder：

```sh
service call ChSystemService 3 s16 persist.sys.default_launcher s16 <包名>
```

GitHub 上那台长虹 65D7H Ultra（Android 14）的记录里，用的就是这条，并且强调「事务码按本机固件核对过」。我这台是另一种情况：`getenforce` 返回 `Permissive`，`setprop` 直接写成功，不用绕 Binder，也不用反编译核对事务码。

![GitHub issue #1409：长虹 65D7H Ultra 同样 ADB 未授权，走 ChSystemService 改成默认桌面](https://raw.githubusercontent.com/dxs1256/my-blog/main/public/images/changhong-tv-issue-1409.png)

判断顺序因此很简单：先看 `getenforce`。`Permissive` 就直接 `setprop`；`Enforcing` 再试 `ChSystemService`，但事务码必须按自己固件反编译确认，**不能照抄数字 3**。

## 🕵️ 顺手挖到的四件事

拆解过程中有几处发现值得记下来，尤其是排查「装上却打不开」的时候：

**黑名单有三份。** `/data/chuserdata/` 下这些文件权限恰好可读：

| 文件 | 作用 | Aerial 是否在内 |
|---|---|---|
| `apprunblacklist` | 禁止运行 | 不在 |
| `installblacklist` | 禁止安装 | 不在 |
| `installdowwhitelist` | 允许发起安装的来源 | — |
| `killbackground` | 后台清理名单 | 权限 0600，读不到 |

App 装上了却打不开，先查这里。被拉黑的常见是当贝、沙发那一批。

**系统服务有 207 个，`Ch*` 是长虹私有接口。** `service list | grep -i ch` 能看到 `ChSystemService`（0）、`TVService`（3）、`checkAppPerm`（39）、`chnet`（40）、`chsecurity.svc`（41）等。

**桌面相关属性不止一条。** 除了主角，还有 `persist.sys.hotel.HomePackageName`（酒店模式，空）、`sys.changhong.launcher.start`、`ro.appcfg.launcher.cpu.level`。

**原厂桌面信息。** 包名 `com.changhong.system.launcher.v2`，Activity 是 `.Launcher`，一直留在系统里。

## 📺 Termux 会被系统杀掉

调试期间 Termux 真被回收过一次，SSH 直接断。这是 Android 12 的通病，几条对策按效果排序。

先看它会不会被反复清理：

```sh
ps -A | grep -c termux      # 进程数
```

`termux-wake-lock` 是必做的一条，但别高估它：

| 项 | 说明 |
|---|---|
| ✅ 作用 | 持一个 wake lock，让 CPU 不进深度休眠，**降低**后台被冻结的概率 |
| ✅ 附带 | Termux 会常驻一条通知，别划掉 |
| ❌ 不保证 | 不能保证永远不被系统杀 |
| ❌ 不解决 | 电视关机重启后 sshd 不会自己起来 |
| 🔓 释放 | `termux-wake-unlock` |
| 📺 屏幕 | 不需要一直亮着，息屏不影响，只要进程活着 |

说白了它是降低概率的可选手段，不是保险箱。要真正开机自启，得装 Termux:Boot：

- 从 F-Droid 下 `com.termux.boot_1000.apk`（v0.8.1），装完**必须手动点一次它的图标**，否则不生效
- 建 `~/.termux/boot/start-sshd`，内容一行：`termux-wake-lock && sshd`
- 同样要求与 Termux 同签名来源

再加上电视管家里的白名单：设置 → 应用管理 → Termux → 允许后台运行、不受电池优化限制。

本机的如实情况：调试期间 Termux 被杀过一次，8022 断开，但 5555 的 adbd 还在——它是系统服务，不受清理影响。恢复方式就是重新打开 Termux 敲 `sshd`。我这次没装 Termux:Boot，所以电视重启后 SSH 仍需手动拉起。

## 🧭 换一台长虹能不能用

拿到另一台长虹电视，按这个顺序跑一遍就知道有没有戏：

```sh
# ① 属性是否存在（最关键）
getprop persist.sys.default_launcher
#    有值 → 这套机制成立
#    空   → 换别的思路

# ② 是否 Permissive
/system/bin/getenforce
#    Permissive → 直接 setprop
#    Enforcing  → 试 ChSystemService，需反编译核对事务码

# ③ 后门服务在不在
/system/bin/service list | grep -i ChSystemService

# ④ 测试写入能力（写无害属性）
setprop persist.sys.probe_test ok && getprop persist.sys.probe_test
```

**① ② 任一通过就有戏。** 已知走通的机型：

| 机型 | 固件 / 系统 | 结果 |
|---|---|---|
| 75T50H | ZH120-V1.00222 / Android 12 | Aerial v2.28，本文这台 |
| 65D7H Ultra | ZM119 / Android 14 | Aerial 1.87，见 issue #1409 |
| 60Q5T | ZLS82GI / Android 8 | 社区记录可用 |

## 📋 附：一键检测脚本

把下面这段存成 `check.sh` 传到电视，`bash check.sh` 直接跑。它把上面所有验证点串在一起：

```bash
#!/data/data/com.termux/files/usr/bin/bash
P=/system/bin
echo "===== 长虹电视换桌面可行性检测 ====="
echo ""
echo "[1] 设备信息"
$P/getprop ro.product.model; $P/getprop ro.build.display.id
$P/getprop ro.build.version.release; $P/getprop ro.build.version.sdk
echo ""
echo "[2] 桌面属性（最关键）"
echo "  default_launcher = [$($P/getprop persist.sys.default_launcher)]"
echo "  hotel            = [$($P/getprop persist.sys.hotel.HomePackageName)]"
echo ""
echo "[3] HOME 当前解析"
$P/pm resolve-activity --user 0 --brief \
    -a android.intent.action.MAIN -c android.intent.category.HOME 2>/dev/null | tail -1
echo ""
echo "[4] SELinux"
$P/getenforce 2>/dev/null || echo "  无法读取"
echo ""
echo "[5] ChSystemService 后门"
$P/service list 2>/dev/null | grep -i ChSystemService || echo "  不存在"
echo ""
echo "[6] 写属性能力测试"
$P/setprop persist.sys.probe_test ok 2>/dev/null
R=$($P/getprop persist.sys.probe_test)
if [ "$R" = "ok" ]; then echo "  OK 可直接 setprop 写 persist 属性"
else echo "  NO 无法写 (返回值=[$R])，需走 ChSystemService"; fi
$P/setprop persist.sys.probe_test "" 2>/dev/null
echo "  清理后=[$($P/getprop persist.sys.probe_test)]"
echo ""
echo "[7] 已装桌面类应用"
$P/pm list packages 2>/dev/null | grep -i -E "launcher|aerial|orchard|emotn"
echo ""
echo "[8] 应用黑名单（Aerial 是否被拦）"
grep -i orchard /data/chuserdata/apprunblacklist 2>/dev/null && echo "  WARN 被运行黑名单拦截！" || echo "  OK 未被拦截"
echo ""
echo "[9] 原厂桌面是否存活"
$P/pm list packages 2>/dev/null | grep "com.changhong.system.launcher.v2" || echo "  WARN 原厂桌面缺失！"
echo ""
echo "===== 检测完成 ====="
```

这台 75T50H 装成之后的输出（节选）：

```
[2] 桌面属性（最关键）
  default_launcher = [app.orchard.tv]
  hotel            = []

[3] HOME 当前解析
app.orchard.tv/.MainActivity

[4] SELinux
Permissive

[6] 写属性能力测试
  OK 可直接 setprop 写 persist 属性
  清理后=[]

[8] 应用黑名单
  OK 未被拦截
```

判读方式就一句：**`[2]` 有值且 `[6]` 为 OK，这套方法就对你这台适用。**

## ⚠️ 真正的风险在别处

这套方案只动了一条 `persist.` 属性，不删不冻结任何系统应用，所以安全边界很清楚：

- 改动前准备好并实测回滚脚本
- 校验 APK 哈希，确认来源
- 从 APK 里提取包名验证，不照抄网上的
- 改完用 `pm resolve-activity` 验证解析

危险的动作是另一批，别混在一起做：

- **禁用或卸载原厂桌面**——长虹桌面绑定了 HDMI 信源切换、图像声音设置，禁用后极易卡标
- 改 system 分区、刷机
- 照抄网上的 Binder 事务码数字

最坏情况是「按 Home 键进不去界面」，不会开不了机——开机流程不依赖 `persist.sys.default_launcher`，系统启动和 logo 都正常。恢复方式有两条：Termux 里 `bash ~/.tvbackup/rollback.sh`，或者直接打开「长虹桌面」应用（我们没删它）。

这台 75T50H 从改属性到现在，Aerial 一直是默认桌面，Home 键、待机唤醒、从 App 按返回退出都实测正常。要提醒的代价有两个：没装 Termux:Boot 时，电视重启后 SSH 不会自己起来，得手动开一次 Termux；厂商推 OTA 有可能把属性重置，升级完把 `getprop` 和 Home 键各验一遍就知道。
