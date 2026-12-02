# DEAD SPACE MOBILE

死亡空间移动版（iOS 端高清移植）

Dead Space Mobile (HD iOS port)

本仓库汇总 Windows、Linux、macOS、Android 和 iOS／iPadOS 的发布、源码与实现方式，也是统一的 Issue 反馈入口。

This repository lists releases, source code, and implementation details for Windows, Linux, macOS, Android, and iOS/iPadOS. Use Issues to report bugs and compatibility problems or to share suggestions.

## 公开源码与下载 / Public source code and downloads

### 公开发布 / Public releases

| 平台 / Platform | 最新发布 / Current releases | 发布目录 / Release index | 实现与源码 / Implementation and source |
| --- | --- | --- | --- |
| WinX86（x86_64） | [R5.1 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261125-r5.1) · [R5.7 预发布 / Pre-release](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases/tag/20261130-r5.7) | [Windows Releases](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases) | HyperHLE、Dynarmic、SDL2，C# WinForms 启动器 / launcher · [仓库 / Repo](https://github.com/SomJsA/HyperHLE_ds_compat-pc) · [启动器目录 / Launcher](https://github.com/SomJsA/HyperHLE_ds_compat-pc/tree/20261130-r5.7/tools/pc-runtime) |
| Android ARM64（arm64-v8a） | [R5.2 DATA／HD 正式版 / Stable](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261125-r5.2) · [R5.3 DATA／HD 手柄实验预发布 / Experimental gamepad pre-release](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases/tag/20261127-r5.3) | [Android Releases](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases) | HyperHLE、Dynarmic 和 SDL2，Java Android 宿主 / Java Android host · [仓库 / Repo](https://github.com/SomJsA/HyperHLE_ds_compat-android) · [Android 目录 / Source](https://github.com/SomJsA/HyperHLE_ds_compat-android/tree/20261127-r5.3/android) |
| iOS／iPadOS ARM64 | [0.4.2 实验预发布 / Experimental pre-release](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT/releases/tag/ios-v0.4.2-experimental) | [iOS Releases](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT/releases) | HyperHLE Android 集成线，ARM 解释器免 JIT / Android-derived HyperHLE host with a no-JIT ARM interpreter · [独立仓库 / Repo](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT) · [解释器目录 / Interpreter](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT/tree/ios-v0.4.2-experimental/src/cpu/arm_interpreter) |

**已收到捐赠的 Mac 和 iPhone SE（第 3 代），iOS 开发已恢复。感谢捐赠者。** 0.4.2 提供未签名的 iPad 实验宿主。iOS／iPadOS 真机游玩待验收。

**iOS development has resumed after we received a donated Mac and iPhone SE (3rd generation). Thank you to the donor.** Version 0.4.2 is an unsigned, experimental iPad host. Testing on physical iOS and iPadOS devices is pending.

### R0.9 桌面候选 / R0.9 desktop candidate

**私有测试，需登录并具有仓库访问权限。 / Private testing. Sign-in and repository access are required.** 六个包采用对应架构的原生 HyperHLE 宿主、Dynarmic 和 SDL2。发布页附校验值。 / The six packages use native HyperHLE hosts with Dynarmic and SDL2. Checksums are on the release page. [R0.9 RC1 预发布 / Pre-release](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/tag/r0.9-rc1) · [发布目录 / Release index](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases) · [源码仓库 / Source repository](https://github.com/SomJsA/DeadSpaceLegacy-R0.9)

| 平台 / Platform | RC1 下载 / Download | 平台实现与目录 / Platform implementation and source |
| --- | --- | --- |
| WinX86（x86_64） | [ZIP](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-windows-x86_64.zip) | C# WinForms 启动器 / launcher · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/5223844f21174b506829f3a32e2ddeada97adc50/tools/r09-desktop) |
| WinARM（ARM64） | [ZIP](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-windows-arm64.zip) | Windows Fiber 客体线程调度 / guest thread scheduling · [调度源码 / Scheduler](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/302fb63a108b2ead3b01ae34c73304b6883d9ac8/src/host_coroutine) · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/302fb63a108b2ead3b01ae34c73304b6883d9ac8/tools/r09-desktop) |
| LinuxX86（x86_64） | [TAR.GZ](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-linux-x86_64.tar.gz) | 原生 ELF 与启动脚本 / Native ELF and launcher script · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/5223844f21174b506829f3a32e2ddeada97adc50/tools/r09-desktop) |
| Linux ARM64 | [TAR.GZ](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-linux-arm64.tar.gz) | 原生 AArch64 ELF 与启动脚本 / Native AArch64 ELF and launcher script · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/5223844f21174b506829f3a32e2ddeada97adc50/tools/r09-desktop) |
| Mac ARM64（Apple Silicon） | [ZIP](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-macos-arm64.zip) | 原生 ARM64 `.app`，临时签名 / Native ARM64 `.app` with ad hoc signing · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/5223844f21174b506829f3a32e2ddeada97adc50/tools/r09-desktop) |
| Mac x86_64（Intel） | [ZIP](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/releases/download/r0.9-rc1/DeadSpaceMobile-r0.9-rc1-macos-x86_64.zip) | 原生 x86_64 `.app`，临时签名 / Native x86_64 `.app` with ad hoc signing · [构建目录 / Build](https://github.com/SomJsA/DeadSpaceLegacy-R0.9/tree/5223844f21174b506829f3a32e2ddeada97adc50/tools/r09-desktop) |

安装包请从上方 Releases 获取。Windows 安装器所需的 marker 文件、高清纹理和最适配的 IPA 可从下方镜像获取。

Get the installers from the Releases pages above. The mirrors below provide the Windows marker file, HD textures, and the best-suited IPA version.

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

Issue 反馈入口：

Issue entry:

- [提交 Issue / Open an Issue](https://github.com/SomJsA/DeadSpaceMobile-Community/issues/new/choose)

欢迎携带无法适配的 IPA 版本提交反馈；请不要在 Issue 中上传游戏资源、个人存档或签名凭据。

IPA compatibility reports are welcome. Please do not upload game resources, personal saves, or signing credentials to Issues.
