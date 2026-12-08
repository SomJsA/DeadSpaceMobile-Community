# DEAD SPACE MOBILE

死亡空间移动版 · 原版跨平台兼容版

Dead Space Mobile Compatibility Edition

本仓库汇总 Windows、Linux、macOS、Android 和 iOS／iPadOS 的发布、源码与实现方式，也是统一的 Issue 反馈入口。

This repository lists releases, source code, and implementation details for Windows, Linux, macOS, Android, and iOS/iPadOS. Use Issues to report bugs and compatibility problems or to share suggestions.

## 公开源码与下载 / Public source code and downloads

### 公开发布 / Public releases

| 平台 / Platform | 最新发布 / Current releases | 发布目录 / Release index | 实现与源码 / Implementation and source |
| --- | --- | --- | --- |
| WinX86（x86_64） | [R6 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261208-r6) · [IPA 兼容表 / Compatibility matrix](https://github.com/SomJsA/HyperHLE_ds_compat-pc/blob/20261208-r6/ADAPTATION-STATUS.md) | [Windows Releases](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases) | HyperHLE、Dynarmic、SDL2，C# WinForms 启动器 / launcher · [仓库 / Repo](https://github.com/SomJsA/HyperHLE_ds_compat-pc) · [启动器目录 / Launcher](https://github.com/SomJsA/HyperHLE_ds_compat-pc/tree/20261208-r6/tools/pc-runtime) |
| Android ARM64（arm64-v8a） | [R5.2 DATA／HD 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261125-r5.2) · [R5.3 DATA／HD 手柄实验预发布 / Experimental gamepad pre-release](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261127-r5.3) | [Android Releases](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases) | HyperHLE、Dynarmic 和 SDL2，Java Android 宿主 / Java Android host · [仓库 / Repo](https://github.com/SomJsA/HyperHLE_ds_compat-android) · [Android 目录 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-android/tree/20261127-r5.3/android) |
| iOS／iPadOS ARM64 | [0.85.1-R4 DATA 公开测试 / Public beta](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85.1-R4) | [iOS Releases](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases) | ARM64 静态转译，无需 JIT / Static ARM64 translation · [仓库 / Repo](https://github.com/SomJsA/DeadSpaceLegacy-iOS) · [AOT 源码 / AOT source](https://github.com/SomJsA/DeadSpaceLegacy-iOS/tree/ios-v0.85.1-R4/tools/ios-ci/guest_aot) |

**感谢为 iOS 开发捐赠 Mac 和 iPhone SE（第 3 代）的玩家。** 0.85.1-R4 DATA 公开测试版内置原版 1.3.34。初步兼容 LiveContainer，已在 iPhone SE（第 3 代）验证冷启动至启动器及进入游戏提示，完整实玩待验。侧载、日志反馈和存档备份步骤请见 [0.85.1-R4 发布说明](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85.1-R4)。

**Thank you to the donors who made iOS development and device testing possible.** The 0.85.1-R4 DATA public beta includes the original 1.3.34 game. Preliminary LiveContainer testing on an iPhone SE (3rd generation) reached the launcher and game startup screens. Full gameplay verification is pending. See the [0.85.1-R4 release notes](https://github.com/SomJsA/DeadSpaceLegacy-iOS/releases/tag/ios-v0.85.1-R4) for sideloading, log reports, and save backups.

现有 Windows x86_64 和 Android 发布线沿用各自的兼容范围。PC R6 增加常见旧 IPA 的适配。WinARM、Linux、macOS 和 iOS／iPadOS 的适配范围为原版 1.3.34，以及内含同版 IPA 和高清纹理的 `vandal.marker`。各平台的 marker 导入和高清纹理验收仍在推进。

Existing Windows x86_64 and Android releases keep their current compatibility scope. PC R6 adds compatibility for common older IPAs. WinARM, Linux, macOS, and iOS/iPadOS target the original 1.3.34 IPA and `vandal.marker` containing that version and HD textures. Marker import and HD texture verification remain in progress for these platforms.

### 其他处于测试阶段的平台 / Other platforms in testing

桌面源码、构建和修复在 [HyperHLE_ds_compat-desktop](https://github.com/SomJsA/HyperHLE_ds_compat-desktop) 统一维护。**0.9 目前为私有测试，BUG 极多。** 有仓库访问权限的测试者可查看 [私有发布目录](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/releases)。Windows x86_64 的公开下载见上表 WinX86 一行。

Desktop source, builds, and fixes are maintained in [HyperHLE_ds_compat-desktop](https://github.com/SomJsA/HyperHLE_ds_compat-desktop). **0.9 is currently private and experimental, with many bugs.** Testers with repository access can see the [private release index](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/releases). For public Windows x86_64 downloads, see WinX86 in the table above.

| 平台 / Platform | 0.9 验证状态 / Test status | 平台实现与源码目录 / Implementation and source |
| --- | --- | --- |
| WinARM（ARM64） | 原生构建及 Fiber／客体执行基础检查通过，待社区实玩 / Native build and basic fiber and guest execution checks, gameplay testing pending | Windows Fiber 客体线程调度 / [Guest scheduler](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/tree/7d6d35633d9aea523185071da672ef2619c75286/src/host_coroutine) · [构建 / Build](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/tree/7d6d35633d9aea523185071da672ef2619c75286/tools/r09-desktop) |
| Linux x86_64 | Debian 虚拟机已测覆盖、续档和退出 / Upgrade, save resume, and exit tested on a Debian VM | 原生 ELF 与启动脚本 / Native ELF and launcher script · [构建 / Build](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/tree/7d6d35633d9aea523185071da672ef2619c75286/tools/r09-desktop) |
| Linux ARM64 | 原生构建及 CLI 检查通过，待社区实玩 / Native build and CLI checks, gameplay testing pending | 原生 AArch64 ELF 与启动脚本 / Native AArch64 ELF and launcher script · [构建 / Build](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/tree/7d6d35633d9aea523185071da672ef2619c75286/tools/r09-desktop) |
| macOS Apple Silicon（ARM64） | 原生构建及包型检查通过，待社区实玩 / Native build and package checks, gameplay testing pending | 原生 ARM64 应用，临时签名 / Native ARM64 app with ad hoc signing · [构建 / Build](https://github.com/SomJsA/HyperHLE_ds_compat-desktop/tree/7d6d35633d9aea523185071da672ef2619c75286/tools/r09-desktop) |

macOS 的 0.9 测试目标为 Apple Silicon，Intel 构建留作私有实验。 / The 0.9 macOS testing target is Apple Silicon. Intel builds remain private experiments.

安装包请从上方 Releases 获取。Windows 安装器所需的 marker 文件、高清纹理和最适配的 IPA 可从下方镜像获取。

Get the installers from the Releases pages above. The mirrors below provide the Windows marker file, HD textures, and the best-suited IPA version.

## Windows PC R6 下载 / Windows PC R6 downloads

Windows R6 的 Release 提供安装器 EXE、内含同一安装器的无密码 ZIP、IPA 兼容表和 SHA-256 清单。EXE 或 ZIP 任选其一。首次安装可直接选自己的原版 IPA，仍推荐匹配 1.3.34 的 `vandal.marker`。覆盖升级时资源来源可留空。

The Windows R6 Release provides the installer EXE, the same installer in a password-free ZIP, the IPA compatibility matrix, and SHA-256 checksums. Choose either installer. You can import your own original IPA directly. The matching 1.3.34 marker remains recommended. Leave the resource field blank when upgrading.

R6 之后，其他 IPA 不再随每次发布逐版跑专项回归。仍接受 Issue 和相关发布帖评论区提交的适配请求。此次验证约花一周，部分用例更久，后续无法承诺 24 小时内解决。

After R6, additional IPAs will no longer receive dedicated regression testing in every release. Compatibility requests remain welcome in Issues and relevant release-post comments. This pass took about a week, and some cases took longer. There is no 24-hour turnaround commitment.

[R6 下载与更新日志 / Downloads and changelog](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261208-r6) · [反馈 / Report an issue](https://github.com/SomJsA/DeadSpaceMobile-Community/issues/new/choose)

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

## Issue 反馈 / Issue feedback

提交 Issue 时请尽量注明：

When opening an Issue, please include:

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

Issue 反馈入口：

Issue entry:

- [提交 Issue / Open an Issue](https://github.com/SomJsA/DeadSpaceMobile-Community/issues/new/choose)

欢迎携带无法适配的 IPA 版本提交反馈；请不要在 Issue 中上传游戏资源、个人存档或签名凭据。

IPA compatibility reports are welcome. Please do not upload game resources, personal saves, or signing credentials to Issues.
