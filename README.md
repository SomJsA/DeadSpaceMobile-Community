# 死亡空间移动版 · 跨平台复原计划
**Dead Space Mobile: Restored**

基于《死亡空间 移动版》原版 iOS 1.3.34 的非官方兼容项目。Windows、Android 和 iOS／iPadOS 已提供公开下载。PC 支持常见旧版 IPA，iOS 公开测试版可通过静态 ARM64 转译运行，无需 JIT。

An unofficial compatibility project for the original Dead Space Mobile on iOS, centered on version 1.3.34. Public builds are available for Windows, Android, and iOS/iPadOS. The PC edition supports common legacy IPAs, and the iOS public test uses static ARM64 translation for JIT-less play.

## 下载 / Downloads

| 平台 / Platform | 推荐下载 / Recommended | 其他版本与说明 / Alternatives and notes |
| --- | --- | --- |
| Windows x64 | [PC R6 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261208-r6) | [IPA 兼容表 / Compatibility matrix](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md) · [历史发布 / Release history](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases) |
| Android ARM64 | [R5.2 DATA／HD 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261125-r5.2) | [R5.3 手柄实验版 / Experimental controller support](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261127-r5.3) · [历史发布 / Release history](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases) |
| iOS／iPadOS ARM64 | [0.89-F3-R7-60FPS DATA 公开测试版 / Public test](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.89-F3-R7-60FPS) | [R4 LiveContainer 初步测试 / Preliminary testing](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85.1-R4) · [历史发布 / Release history](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases) |

[报告问题 / Report an issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

## 游戏内画面对照 / In-game visual comparisons

两张图中，标为 **Reference** 的最左栏均为原版 Android 材质，其余栏为 iOS 材质。Android 截图的具体版本和画质设置尚未确认，各栏的取帧和镜头角度也不同。

In both comparisons, the leftmost panel labeled **Reference** shows textures from the original Android edition. The remaining panels show iOS textures. The exact Android build and graphics settings are unconfirmed, and the frames and camera angles differ.

![RIG 护甲 · 左为 Android，右为 iOS / RIG armor, Android on the left and iOS on the right](media/Dead-Space-textures-corridor.png)

**RIG 图两边都带有信用点增幅器（Credit Booster）、武器输出模块（Weapon Output Module）和护甲完整性模块（Armor Integrity Module）这三件附件。它们原先通过 iOS App Store 内购取得。现在只能通过修改支持它们的后期 iOS 存档恢复；原版 Android 及对照过的早期 iOS 存档没有这些对应键。 [原 iOS 商店说明存档](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

**Both RIG panels show the Credit Booster, Weapon Output Module, and Armor Integrity Module.** Originally sold through iOS App Store in-app purchases, they can now be restored by editing a compatible later iOS save. The corresponding keys are absent from the original Android saves and the early iOS saves examined. [Archived App Store description](https://gamefaqs.gamespot.com/iphone/620197-dead-space/data#description)

<details>
<summary>尸变体材质 / Necromorph textures</summary>

![尸变体材质 · 左为 Android，中间和右侧为 iOS / Necromorph textures, Android on the left and iOS in the other two panels](media/Dead-Space-textures-combat.png)

</details>

## 模式与武器 / Modes and weapons

原版 Android 发行版只有剧情。后期 iOS 版的「开始游戏」菜单还提供章节选择、无尽模式和夺命 5 分钟。下图为 PC 兼容版运行原版 iPad 1.3.11 时的英文菜单实拍。

The original Android release has Story mode. Later iOS releases add chapter selection, Endless, and 5 Minutes to Kill. The English menu below was captured on PC while running the original iPad 1.3.11 release.

![英文模式选择 / English Play menu with Story, Chapters, Endless, and 5 Minutes to Kill](media/ios-play-modes-en.jpg)

**重型脉冲步枪（Heavy Pulse Rifle）** 也是后期 iOS 更新加入的武器。原版 Android 发行版的武器表没有它。下图为 PC 兼容版的游戏内实拍。 [当年 iOS 更新报道](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

**The Heavy Pulse Rifle** was also introduced in a later iOS update. The original Android release lacks it. The screenshot below was captured in gameplay on the PC compatibility build. [Contemporary coverage of the iOS update](https://www.pocketgamer.com/dead-space/dead-space-ios-updated-with-new-survival-mode-heavy-pulse-rifle/)

![PC 兼容版游戏内的重型脉冲步枪 / Heavy Pulse Rifle in gameplay on the PC compatibility build](media/heavy-pulse-rifle.jpg)

## 安装与平台状态 / Installation and platform status

- **Windows x64** — R6 的 EXE 与无密码 ZIP 含同一安装器。首次安装可导入表中支持的原版 IPA，推荐匹配 1.3.34 的 `vandal.marker`。覆盖升级可留空资源来源。旧版 IPA 的完整游玩验证进度见兼容表。  
  R6 ships the same installer as an EXE and a password-free ZIP. On first install, import a supported original IPA or use the recommended 1.3.34 `vandal.marker`. Existing users can leave the resource field blank when upgrading. See the matrix for legacy IPA playthrough coverage.
- **Android ARM64** — R5.2 DATA 使用原版纹理，HD 内置 4× 高清纹理并默认启用高级光影。R5.3 的 USB 和蓝牙手柄支持为实验功能。  
  R5.2 DATA uses original textures. HD includes 4× textures and enables advanced lighting by default. USB and Bluetooth controllers are experimental in R5.3.
- **iOS／iPadOS** — R7 提供未签名 DATA IPA，需签名侧载。iPhone SE（第 3 代）已实机试玩。iPhone Duo 的内外屏和翻盖切换为实验功能，目前公开验证来自模拟器。新版加入按启动时屏幕比例调整视野，已知问题见对应发布说明。  
  Sign and sideload the unsigned R7 DATA IPA. Gameplay was tested on an iPhone SE (3rd generation). The iPhone Duo's inner and outer displays and fold transitions are experimental, with public verification so far in the simulator. The build adapts the field of view to the display at game launch. See the release notes for known issues.
- **Windows ARM64、Linux、macOS** — 桌面 0.9 仍处于私有测试。目标为原版 1.3.34。Linux x64 已做 Debian VM 的覆盖、续档和退出测试。macOS 目标为 Apple Silicon，Intel 为私有实验。  
  Desktop 0.9 is in private testing and targets the original 1.3.34. The Linux x64 build was tested in a Debian VM for upgrades, save resume, and exit. The macOS target is Apple Silicon. Intel builds are private experiments. [有权限的测试者 / Private desktop releases](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/releases)

PC R6 之后，旧版 IPA 仍可通过 Issue 或发布帖评论提交适配请求。逐版专项回归与处理时间以实际安排为准。  
Legacy IPA compatibility requests remain welcome through Issues and release comments. Dedicated regression coverage and turnaround depend on the request.

## marker 与高清资源 / Marker and HD resources

以下镜像均包含 PC 安装所需的 `vandal.marker`、高清纹理以及最适配的 IPA 版本。已有旧 marker 可以继续沿用。

All mirrors below include `vandal.marker` for PC installation, HD textures, and the best-suited IPA version. Existing marker files can continue to be used.

| 镜像 / Mirror | 链接 / Link | 访问信息 / Access |
| --- | --- | --- |
| MEGA | [下载 / Download](https://mega.nz/folder/J6pDTLxK#SNPFjStjTsbSzP0d1FWQ2Q) | 无需额外提取码 / No extra code |
| 百度网盘 / Baidu Netdisk | [下载 / Download](https://pan.baidu.com/s/1nlvVQSbl540G1ibmVWjaTQ) | 提取码 / Access code: `s0mj` |
| 夸克网盘 / Quark Netdisk | [下载 / Download](https://pan.quark.cn/s/6805b3cc67ea?pwd=2wp7) | 提取码 / Access code: `2wp7` |

请使用安装器选择资源来源；不要把游戏资源、个人存档或签名凭据提交到本仓库。

Use the installer to select a resource source. Do not upload game resources, personal saves, or signing credentials to this repository.

## 源码、沿革与致谢 / Source, history, and credits

| 平台 / Platform | 源码与实现 / Source and implementation |
| --- | --- |
| Windows x64 | [源码 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-pc) · [WinForms 启动器 / Launcher](https://github.com/SomJsA/HyperHLE_ds_compat-pc/tree/20261208-r6/tools/pc-runtime) |
| Android | [源码 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-android) · [Android 宿主 / Host](https://github.com/SomJsA/HyperHLE_ds_compat-android/tree/20261127-r5.3/android) |
| iOS／iPadOS | [源码 / Source](https://github.com/SomJsA/DeadSpaceLegacy-iOS) · [ARM64 静态转译 / AOT](https://github.com/SomJsA/DeadSpaceLegacy-iOS/tree/ios-v0.89-F3-R7-60FPS/tools/ios-ci/guest_aot) |
| Windows ARM64、Linux、macOS | [桌面源码（需权限） / Desktop source (restricted access)](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) |

感谢 touchHLE 和 HyperHLE 的开发者、提供测试设备的玩家，以及参与汉化、反馈与复测的社区成员。早期 PC 兼容工作以 HyperHLE `2281c14` 为基线，针对 1.3.34 修复了 C++ RTTI、EAGL 帧呈现与 UIKit/CoreGraphics 兼容问题。后续逐步加入桌面输入适配、高清文字和 iOS 无 JIT 静态转译。

Thanks to the touchHLE and HyperHLE developers, the players who donated test devices, and the community members who contributed translations, reports, and testing. The early PC work used HyperHLE `2281c14` as its baseline and addressed C++ RTTI, EAGL frame presentation, and UIKit/CoreGraphics compatibility for 1.3.34. Later work added desktop input, HD text, and JIT-less static translation for iOS.

[HyperHLE 基线 / Baseline](https://github.com/HyperHLE/HyperHLE/commit/2281c14) · [touchHLE 记录 / Compatibility records](https://appdb.touchhle.org/apps/1312) · [PC 兼容改动 / Compatibility changes](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/CHANGES.md#2-run-time-compatibility-the-interesting-part)

原作由 IronMonkey Studios 开发、Electronic Arts 发行。兼容层的源码许可证见各源码仓库。游戏及截图中的原作内容归各自权利人。  
The original game was developed by IronMonkey Studios and published by Electronic Arts. Compatibility code is covered by the licenses in the source repositories. The game and original content shown in screenshots belong to their respective rights holders.

## Issue 反馈 / Issue feedback

提交 Issue 时请带上这些信息。

Include the following information in your report.

- 使用的平台和系统版本 / Platform and OS version
- 当前版本号 / Current version
- 具体 IPA 版本或文件指纹（如适用） / IPA version or file fingerprint, if applicable
- 可复现步骤 / Reproduction steps
- 日志或截图（请先移除个人信息） / Logs or screenshots, with personal information removed first

### iOS playtest reports

- **复现信息 / Reproduction** — 请注明设备型号、iOS/iPadOS 版本、测试版编号和复现步骤。性能问题请补充画质设置、场景、游玩多久后出现，以及大致帧率或截图。  
  Include your device model, iOS/iPadOS version, test build, and steps to reproduce. For performance reports, include graphics settings, the scene, how long you had been playing, and approximate FPS or a screenshot if available.
- **日志 / Logs** — 复现后打开「文件 → 我的 iPhone（或我的 iPad）→ DSL 3x FPS」，复制 `host-log.txt`。掉帧或卡顿可附 `Performance` 里对应那次试玩的记录。公开上传前请移除个人信息。  
  After reproducing the issue, go to **Files → On My iPhone (or On My iPad) → DSL 3x FPS** and copy `host-log.txt`. For stutters or FPS drops, also include the matching session from `Performance` if present. Remove personal information from logs and screenshots before posting.
- **复现存档 / Reproduction saves** — 在启动器选择「存档 → 游戏资料夹 → 抢救存档与设置」导出。请在 Issue 里注明有可复现的存档，等维护者联系后私下分享。  
  In the launcher, choose **Saves → Data Folder → Rescue Saves and Settings**. Mention in your issue that you have a reproduction save. Share the exported files privately if a maintainer asks for them.

- [提交 Issue / Open an Issue](https://github.com/SomJsA/DeadSpaceMobile-Restored/issues/new/choose)

欢迎携带无法适配的 IPA 版本提交反馈；请不要在 Issue 中上传游戏资源、个人存档或签名凭据。

IPA compatibility reports are welcome. Please do not upload game resources, personal saves, or signing credentials to Issues.
