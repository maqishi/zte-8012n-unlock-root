# ZTE 8012N（Blade 20 5G）解锁 + Root + 精简详细教程

> 这台机子网上一直没人写完整教程，我（Man）和我的 AI 助手豆沙包在 2026-12-30 实机走完了一遍，把每一步、每个坑都记下来。照着做就行，别跳步。
>
> 工具是开源的 [mtkclient](https://github.com/bkerler/mtkclient)（作者 bkerler 及贡献者），本文只是实测记录，功劳归原作者。

![Orange State 解锁成功](images/01-orange-state.jpg)

## 机型参数（实测这台）

| 项目 | 值 |
|---|---|
| 型号 | ZTE 8012N（Blade 20 5G） |
| 芯片 | 联发科 MT6853（天玑 720/800 同平台） |
| 系统 | Android 10，版本 `ZTE_8012N_JDV1.0.0B17` |
| 屏幕 | 6.52 英寸水滴屏，WiFi 5 |
| 5G 频段 | n1 / n3 / n28 / n41 / n78（无 n79） |
| 分区 | A/B 双槽（实测活动槽 _a） |

路线定版：**原厂系统 Root + 精简，保 5G**。不刷 GSI（大概率丢 5G/相机/指纹），没有专属 TWRP/Lineage，也没有真 MIUI 移植，想要小米味只能靠桌面+图标仿。

## 红线（先看完再动手）

1. **改过系统后永不回锁 BL**，回锁校验不过直接变砖。
2. **SP Flash Tool 永不用 Format All + Download**，会丢 IMEI/基带。只用 Download Only。
3. `nvram`、`nvdata`、`persist`、`protect1/2` 只备份、永不乱刷，那是信号命根子。
4. 解锁清数据，照片账号先备份。
5. 没做全分区备份之前，不许解锁。

## 要下载什么

| 东西 | 来源 | 说明 |
|---|---|---|
| mtkclient | https://github.com/bkerler/mtkclient | 解锁/备份主力，开源 |
| Python 3.10+、Git | 官网 | 跑 mtkclient |
| MTK VCOM 驱动 + UsbDk | mtkclient 仓库 README 链接 | Windows 必装；注意：装了天翼云的电脑自带新版 UsbDk 但缺 dll，会和官方 1.0.22 冲突装不上，别乱卸天翼云，换台电脑或用 Linux 小主机 |
| Magisk | https://github.com/topjohnwu/Magisk | 实测 29.0 修补成功，后更新到 30.6 |
| Lawnchair 12.1.0 | https://github.com/LawnchairLauncher/lawnchair | 无抽屉桌面（安卓 10 兼容；POCO 新版要安卓 11+，别下） |
| LSPosed v1.9.2 Zygisk 版 | https://github.com/LSPosed/LSPosed | 治安装弹窗用 |
| InstallerX Revived | https://github.com/China-BlueFat/InstallerX-Pirated | 替代安装器 |
| InxLocker **1.4** | https://github.com/Chimioo/InxLocker | 1.6 要 Xposed API 101，这台 LSPosed 是 API 100，必须用 1.4 |
| Via 浏览器 | 官方渠道（包名 mark.via） | 精简会把浏览器删光，先备一个 |
| 微信输入法 | https://z.weixin.qq.com/android/download?channel=website | 实测 4.0.5 |
| Tailscale | https://pkgs.tailscale.com | 远程控制用，可选 |

电脑环境：Windows 能做但驱动坑多；我们是在 Linux 小主机（飞牛 N5105）上跑的，插线按音量键，其余全远程命令，顺得多。

## 第一步：全分区备份（最重要）

```bash
git clone https://github.com/bkerler/mtkclient
cd mtkclient
pip install -r requirements.txt
python mtk.py rl --skip=userdata backup_8012n
```

手机关机，按住**音量上+音量下**不放插 USB，进 BROM，工具识别后松手，等读完。

实测：61 个文件、共 11G，日志 `All Dumped partitions success`。检查 `boot_a/boot_b`（40M）、`vbmeta_a/b`（8M）、`nvram/nvdata`（64M）、`super`（9.7G）都在且非 0 字节。备份再复制一份到 NAS/网盘，两份才算数。

## 第二步：解锁 BL + 清数据

```bash
python mtk.py da seccfg unlock
```

同样关机按住音量上+下插线。日志出现 `Successfully wrote seccfg` 就是成了（进程可能挂住不退，成功后手动结束即可）。

清数据两条路：`python mtk.py e metadata,userdata,md_udc`，或者开机进中兴原厂 recovery 点「清除数据」→「恢复出厂设置」（我们实测走的这条，一样干净）。下图就是解锁后手机自己进的原厂 recovery（安卓系统修复模式）主界面，音量键选择、电源键确认：

![原厂 recovery 主界面：重启系统/清除数据/关机/高级选项](images/05-recovery.jpg)

开机出现 **Orange State / Your device has been unlocked** 警告，5 秒后正常进系统——这是解锁成功的标志，以后每次开机都有，别想着删它（它在 lk 里，乱改不开机，不值当）。

## 第三步：Magisk Root

1. 备份里的 `boot_a.bin` 传到手机，装 Magisk。
2. Magisk → 安装 → 选择并修补一个文件 → 选 boot，生成 `magisk_patched-*.img` 传回电脑。
3. 手机进 fastboot（`adb reboot bootloader`），确认 `fastboot getvar unlocked` 是 yes、当前槽位对，再刷：

```bash
fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta_a.bin
fastboot flash boot_a magisk_patched-xxx.img
fastboot reboot
```

注意槽位：活动槽是 _a 就刷 _a，别照抄别人的 boot。开机 `adb shell su -c id` 显示 `uid=0 ... context=u:r:magisk:s0` 就是 Root 成功。

顺手开 Zygisk 和 DenyList 强制执行（Magisk 设置里，或改数据库），重启一次确认 Root 还在。

## 第四步：精简（可恢复优先）

全部用 `pm uninstall --user 0 包名`，不动系统分区，删错了 `cmd package install-existing 包名` 就能装回来。

实测删掉的（推广/预装）：

```
zte.com.market（应用商店，想留就别删，我们后来恢复了）
com.ume.browser cn.zte.music com.zte.videoplayer com.zte.videoeditor
com.zte.timestories com.zte.assistant com.zte.aiengine
com.zte.heartyservice com.zte.heartyservice.strategy com.zte.aliveupdate
com.zte.servicehall com.zte.nps com.zte.mifavor.miboard（负一屏）
com.zte.mifavor.zsearch com.zte.livewallpaper com.ibimuyu.lockscreen（锁屏海报）
com.care.remotedesktop com.zte.zdm com.zte.zdmdaemon com.zte.zdmdaemon.install
com.zte.retrieve com.sina.weibo com.UCMobile com.achievo.vipshop
com.chaozh.iReaderFree com.zte.manual com.zte.userguide com.zte.gamemode
com.zte.quickgame com.care.sossetting com.care.oldservice
com.zte.present.healthcode com.zte.zmall com.baidu.BaiduMap
com.tencent.news com.baidu.searchbox cn.wps.moffice_eng
com.jingdong.app.mall com.jd.ph com.jd.smart com.tencent.mm com.tencent.qqlive
com.zte.halo.app（语音助手真身） com.zte.handservice（中兴客服真身）
cuuca.sendfiles（备份助手真身） com.time.market.app（京东应用市场）
com.zte.magnifier（放大镜，按需）
```

坑：语音助手、客服、备份助手第一眼猜的包名都不对，图标还在就是没删对，点开图标看前台 Activity 才找到真身。

保留的：天气、收音机、自带应用商店、相机、指纹/人脸、原厂桌面（当兜底别删）。电话短信设置 SystemUI 一律别动。

## 第五步：无抽屉桌面

装 Lawnchair 设默认桌面，上滑手势设「不执行任何操作」，应用平铺桌面。POCO 桌面试过：能装的旧版关不掉抽屉，新版安卓 10 装不上，放弃。

![桌面](images/03-desktop.jpg)

## 第六步：微信输入法系统化

目标：微信输入法当系统应用+默认，自带搜狗删掉。

做法：Magisk 模块 overlay 到 `/system/app/WeType/WeType.apk`。**大坑**：只放 APK 会闪退 `couldn't find "libc++_shared.so"`，必须把 APK 里 `lib/arm64-v8a/*.so`（实测 57 个）全解出来放模块的 `system/app/WeType/lib/arm64/`，重启才正常。

设默认：`settings put secure default_input_method com.tencent.wetype/.plugin.hld.WxHldService`，验证能打开设置页不崩，再删搜狗 `pm uninstall --user 0 com.sohu.inputmethod.sogou.zte`。

## 第七步：治「外部来源风险」安装弹窗

中兴安装器自己查，光给 `REQUEST_INSTALL_PACKAGES` 权限、关校验都没用，实测无效。

有效组合：**LSPosed v1.9.2（Zygisk）+ InxLocker 1.4 + InstallerX Revived**。

1. Magisk 刷 LSPosed 模块，重启，管理器显示已激活（API 100）。
2. 装 InxLocker **1.4**（1.6 要 API 101 激活不了），作用域勾系统框架，里面选默认安装器为 InstallerX。
3. InstallerX 默认配置授权方式改 ROOT 保存。
4. 验证：点开一个 APK 文件，直接进 InstallerX 安装框，无外部来源弹窗，安装成功。

注意：命令行 `pm install`（shell 会话）不走拦截，还会弹中兴弹窗；日常点 APK 文件装没问题，远程装用 root 静默。

## 第八步：USB 默认文件传输

插线总弹用途选择、重启后停在充电模式 adb 连不上，两个一起治：

1. 开发者选项 → **默认 USB 配置** → 文件传输（系统自带选项，别去禁用弹窗组件，禁了重启就没人切模式）。
2. Magisk 模块 `system.prop` 写 `persist.sys.usb.config=mtp,adb`，开机脚本再 `setprop sys.usb.config mtp,adb`。
3. 重启验收：adb 自动回来，不用手动选。

![USB 设置](images/04-usb-settings.jpg)

## 第九步：状态栏显秒 + 隐藏 VPN 图标

系统自带开关，厂商没给入口，一条命令开：

```bash
settings put secure clock_seconds 1
settings put secure icon_blacklist vpn
```

![状态栏显秒](images/02-clock-seconds.jpg)

## 第十步：Tailscale 系统应用（可选，远程控制）

和输入法一样 Magisk 模块 overlay 到 `/system/app/Tailscale/Tailscale.apk`（带 arm64 native libs）。注意精简后系统没浏览器，Tailscale 登录按钮按了没反应——先装 Via 设默认浏览器，再登录。登录必须本人操作。

## 验收清单

- [ ] Orange State 警告后正常进系统
- [ ] Root uid=0，重启后还在
- [ ] 5G/电话/短信/相机/指纹正常（插卡实测）
- [ ] 桌面无抽屉、无推广通知
- [ ] 点 APK 安装无外部来源弹窗
- [ ] 重启后 adb 自动回来
- [ ] 全分区备份存两份

## Recovery 说明（这台没有 TWRP，别乱刷）

先说清：**8012N 没有专用 TWRP，也没有 LineageOS 等第三方 ROM**。网上搜到的「8012N TWRP/recovery.img」基本是模板站拼凑或别的机型通用包，来路不明，刷进去轻则进不了 recovery，重则不开机。**不要刷任何来路不明的 recovery。** 这台的路线是原厂系统 + Magisk 模块，所有改动都走模块 overlay 和 `pm uninstall --user 0`，根本不需要第三方 recovery。

原厂 recovery 还在，正常用（实拍主界面，解锁后清数据就是在这里点「清除数据」→「恢复出厂设置」）：

![原厂 recovery（安卓系统修复模式）主界面](images/05-recovery.jpg)

- **进法**：关机后按住**音量上 + 电源键**开机，看到中兴 logo 松电源、继续按住音量上，进「安卓系统修复模式」（原厂 recovery）。也能在系统里 `adb reboot recovery`。
- **恢复出厂**：recovery 里选「恢复出厂设置」确认即可。我们解锁后实际就是走这条清的数据——解锁命令成功后手机自己进了原厂 recovery，点恢复出厂，重启就干净进系统，比命令行擦分区还省事。
- **Orange State**：解锁后每次开机先显示 Orange State / Your device has been unlocked 警告，约 5 秒后正常进系统。这是解锁标志，不是故障。警告在 lk 里，没有成熟补丁，别改，改坏不开机。
- 原厂 recovery 功能就清数据、重启这些，没有刷 zip、没有备份系统，别指望它干 TWRP 的活。备份靠第一步的 mtkclient 全分区读回，那才是这台的「备份」。

真出事救砖也不靠 recovery，靠 BROM：

- 能进 BROM（关机按住音量上+下插 USB）：mtkclient 把备份分区写回，如 `python mtk.py w boot_a boot_a.bin`，写回后清一次 userdata 再开机。
- SP Flash Tool 加载原厂包 scatter，选 **Download Only**，永不 Format All（会丢 IMEI/基带）。
- 改过系统后永不回锁 BL，回锁校验不过直接变砖。

## 变砖救回

- 能进 BROM：mtkclient 把备份分区写回，如 `python mtk.py w boot_a boot_a.bin`。
- SP Flash Tool 加载原厂包 scatter，选 **Download Only**，永不 Format All。
- 写回后清一次 userdata 再开机。

## 已知遗留

- Magisk 应用更新到 30.6 后，boot 里 daemon 还是 29.0 修补版，要同步需在应用内点直接安装再重启（不影响用）。
- DenyList 逐应用勾选按自己银行 App 来，藏 Root 藏不住 BL 解锁，查 Play Integrity 死严的银行可能仍拦，换未解锁手机登录。
- MIUI 图标包没找到可靠来源，没强行装。

---

署名：Man / 豆沙包（AI 助手）实测整理。工具版权归 mtkclient、Magisk、LSPosed、Lawnchair 等开源作者。刷机有风险，备份先行，后果自负。
