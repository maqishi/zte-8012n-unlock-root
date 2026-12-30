---
name: zte-8012n-unlock-root
description: ZTE 8012N (Blade 20 5G, MT6853, Android 10) 解锁BL、Magisk Root、精简、微信输入法系统化、安装弹窗修复、USB默认、显秒、Tailscale系统应用的实测流程。任何AI照此执行。
---

# ZTE 8012N 解锁 Root 精简 — AI 执行技能

你是执行者。用户负责：插线、按音量键、点手机确认、登录账号。你负责其余全部命令。一步一验，验完再下一步，不许跳步，不许未验证就报成功。

## 设备事实（先核对，不符就停）
- 型号 ZTE 8012N，MT6853，Android 10，版本 ZTE_8012N_JDV1.0.0B17，A/B槽。
- `adb shell getprop ro.product.model` / `getprop ro.build.display.id` / `getprop ro.boot.slot_suffix` 核对。
- 电量60%以上，原装线直插，不用Hub。

## 红线（违反任意一条立即停）
1. 改过系统后永不回锁BL。
2. SP Flash Tool永不用Format All，只用Download Only。
3. nvram/nvdata/persist/protect1/2只备份不刷。
4. 没完成全分区备份并验证，不许解锁。
5. 解锁清数据，先确认用户已备份且同意清数据。

## 下载清单（只用这些来源）
- mtkclient: https://github.com/bkerler/mtkclient （作者bkerler，开源）
- Magisk: https://github.com/topjohnwu/Magisk （实测29.0修补成功，后更新30.6）
- Lawnchair 12.1.0: https://github.com/LawnchairLauncher/lawnchair
- LSPosed v1.9.2 Zygisk: https://github.com/LSPosed/LSPosed
- InstallerX Revived: https://github.com/China-BlueFat/InstallerX-Pirated
- InxLocker 1.4（不要1.6，要API101）: https://github.com/Chimioo/InxLocker
- 微信输入法: https://z.weixin.qq.com/android/download?channel=website
- Tailscale: https://pkgs.tailscale.com
- Via浏览器 mark.via 官方渠道。
- Windows需MTK VCOM驱动+UsbDk（mtkclient README链接）；天翼云自带UsbDk缺dll会冲突，优先Linux主机执行。

## 步骤1 全分区备份
```
git clone https://github.com/bkerler/mtkclient && cd mtkclient
pip install -r requirements.txt
python mtk.py rl --skip=userdata backup_8012n
```
提示用户：关机，按住音量上+下插USB，进BROM后松手。
验收：日志含 `All Dumped partitions success`；boot_a/b约40M、vbmeta_a/b约8M、nvram/nvdata约64M、super约9.7G，无0字节关键文件。让用户把备份复制第二份到NAS/网盘。

## 步骤2 解锁+清数据
```
python mtk.py da seccfg unlock
```
同法进BROM。日志 `Successfully wrote seccfg` 即成功，进程挂住可手动结束。
清数据二选一：`python mtk.py e metadata,userdata,md_udc`，或原厂recovery恢复出厂设置。
验收：开机Orange State警告5秒后进系统。告诉用户此警告每次开机都有，不要尝试删除（在lk里，改坏不开机）。

## 步骤3 Magisk Root
1. 备份boot_a.bin（按活动槽选）传手机，装Magisk，应用内修补该文件，得magisk_patched-*.img传回电脑。
2. `adb reboot bootloader`，`fastboot getvar unlocked` 应为yes，`fastboot getvar current-slot` 确认槽位。
3. 刷（槽位按实测替换_a/_b）：
```
fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta_a.bin
fastboot flash boot_a magisk_patched-xxx.img
fastboot reboot
```
验收：`adb shell su -c id` 输出uid=0且context含magisk。开Zygisk+DenyList强制执行，重启再验Root。

## 步骤4 精简
只用 `adb shell pm uninstall --user 0 <包名>`，恢复用 `cmd package install-existing <包名>`。
可删清单见仓库README第四步。保留：天气、收音机、自带应用商店（用户要留）、相机、指纹人脸、原厂桌面兜底。禁删电话短信设置SystemUI。
图标还在=包名猜错，点开图标查前台Activity找真包名（语音助手com.zte.halo.app、客服com.zte.handservice、备份助手cuuca.sendfiles）。

## 步骤5 桌面
装Lawnchair设默认HOME，上滑手势设不执行任何操作，应用平铺桌面。不要POCO（旧版关不掉抽屉，新版需Android11+）。
验收：resolve-activity HOME为app.lawnchair，上滑不进抽屉。

## 步骤6 微信输入法系统化
Magisk模块overlay `/system/app/WeType/WeType.apk`，必须同时把APK内lib/arm64-v8a/*.so解到模块`system/app/WeType/lib/arm64/`，否则闪退couldn't find libc++_shared.so。
```
settings put secure default_input_method com.tencent.wetype/.plugin.hld.WxHldService
```
验收：系统应用列表含com.tencent.wetype，设置页打开无FATAL，用户实测打字。然后删搜狗com.sohu.inputmethod.sogou.zte。

## 步骤7 安装弹窗修复
appops/关校验无效，不要再试。装LSPosed v1.9.2 Zygisk模块重启验激活(API100)；装InxLocker 1.4作用域勾系统框架，默认安装器选InstallerX；InstallerX授权方式改ROOT保存。
验收：VIEW intent打开APK进InstallerX无外部来源弹窗且安装成功。告知用户shell pm install仍会弹，远程安装用root静默或VIEW intent。

## 步骤8 USB默认
开发者选项默认USB配置选文件传输（用户点）。Magisk模块system.prop写`persist.sys.usb.config=mtp,adb`，service.sh开机`setprop sys.usb.config mtp,adb`。不要禁用USB弹窗组件。
验收：重启后adb自动出现，sys.usb.config=mtp,adb。

## 步骤9 显秒/VPN图标
```
settings put secure clock_seconds 1
settings put secure icon_blacklist vpn
```
验收：读回值正确，用户看状态栏带秒、无VPN图标。

## 步骤10 Tailscale系统应用（可选）
先装Via设默认浏览器（无浏览器时Tailscale登录按钮无反应）。Magisk模块overlay `/system/app/Tailscale/Tailscale.apk`含arm64 libs。登录必须用户本人，停在登录页交给他。
验收：pm list packages -s含com.tailscale.ipn，用户确认Connected。

## 收尾验收（逐项报实测值）
Orange State后进系统、Root重启后在、5G电话短信相机指纹（用户插卡测）、桌面无抽屉、APK安装无弹窗、重启adb自动回、备份两份。未验的明说未验。
息屏操作时：超时15s、亮度低、完事`input keyevent 223`并验mWakefulness=Asleep。

## Recovery（无TWRP，禁止乱刷）
- 8012N无专用TWRP、无LineageOS，网上recovery.img多为模板站拼凑。禁止刷任何来路不明recovery；本流程改动全走Magisk模块overlay与pm uninstall --user 0，不需要第三方recovery。
- 原厂recovery进法：关机按音量上+电源，logo后松电源续按音量上，进安卓系统修复模式；或`adb reboot recovery`。
- 恢复出厂：recovery选「恢复出厂设置」。实测解锁后即用它清数据，干净有效，可替代mtkclient擦分区。
- Orange State警告每次开机约5秒后进系统，是解锁标志非故障，在lk里禁止尝试删除。
- 原厂recovery无刷zip/备份功能，备份靠mtkclient全分区读回。

## 救砖
能进BROM用mtkclient写回备份分区；或SP Flash原厂包Download Only。写回后清userdata。永不Format All，永不回锁。
