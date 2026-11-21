# DEAD SPACE MOBILE

死亡空间移动版（iOS 端高清移植）

Dead Space Mobile (HD iOS port)

本仓库是项目的公开说明、源码导航和统一 Issue 反馈入口，用于收集 PC 与 Android 版本的问题、建议与兼容性反馈。

This repository provides the public project overview, source-code navigation, and a unified Issue entry for PC and Android bug reports, suggestions, and compatibility feedback.

## 公开源码与下载 / Public source code and downloads

PC 与 Android 版本的源码均已公开。

The PC and Android source repositories are public.

| 平台 / Platform | 源码仓库 / Source repository | 发布版本与下载 / Releases and downloads |
| --- | --- | --- |
| PC（Windows） / PC (Windows) | [HyperHLE_ds_compat-pc](https://github.com/SomJsA/HyperHLE_ds_compat-pc) | [PC Releases](https://github.com/SomJsA/HyperHLE_ds_compat-pc/releases) |
| Android（安卓） / Android | [HyperHLE_ds_compat-android](https://github.com/SomJsA/HyperHLE_ds_compat-android) | [Android Releases](https://github.com/SomJsA/HyperHLE_ds_compat-android/releases) |
| iOS／iPadOS（实验归档） / iOS / iPadOS (archived experiment) | [DeadSpaceLegacy-iOS-NoJIT](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT) | [iOS 0.4.2 实验预发布 / Experimental pre-release](https://github.com/SomJsA/DeadSpaceLegacy-iOS-NoJIT/releases/tag/ios-v0.4.2-experimental) |

源码、构建说明和对应平台的最新发布版本请查看上述仓库。

See the repositories above for source code, build instructions, and the latest platform releases.

iOS 是已归档的实验路线，0.4.2 提供未签名的免 JIT iPad 宿主。**iOS 开发已暂停，在有大佬愿意借一台 Mac 给我们调试之前，无法继续推进。**

The iOS branch is archived. Version 0.4.2 is an unsigned, experimental no-JIT iPad host. **iOS development is paused until someone in the community can lend us a Mac for debugging.**

本仓库作为统一的 Issue 反馈入口。安装包请从上述 Releases 获取；PC 安装所需的 marker 文件、高清纹理和最适配的 IPA 可从下方镜像获取。

This repository is the unified Issue feedback entry. Get the installers from the Releases pages above. The mirrors below provide the PC marker file, HD textures, and the best-suited IPA version.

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
