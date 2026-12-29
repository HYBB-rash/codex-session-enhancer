# Codex session Enhancer

**多个任务一起跑时，先看哪一个需要你。**

Codex session Enhancer 是一个独立开发的桌面增强工具。它为官方桌面客户端中的 Codex 会话提供侧栏和看板。需要你回答、批准或检查结果的会话会集中显示，其余任务可以继续运行。

[下载与更新记录](https://github.com/HYBB-rash/codex-session-enhancer/releases) · [反馈问题](https://github.com/HYBB-rash/codex-session-enhancer/issues) · [English](#english)

> 目前正在验证首个公开版本，暂无公开安装包。日常工作请继续使用官方客户端。

## 可以怎么用

- **先处理等你的事。** 在侧栏查看已阻塞和待审阅的会话，点开后回到原会话处理。
- **给稍后再做的事留个提示。** 任务结束后，没空审阅的会话可以先搁置到待处理，给卡片写张便利贴。
- **按项目查看进展。** 看板按待处理、进行中、已阻塞和待审阅分组。需要时展开看板，平时收起，让出工作区。
- **管理远程会话。** 远程管理默认关闭。在 Codex 中连接设备后，可在看板的「连接与同步」里按设备开启。远端无需另装增强工具。

## 安装前

请先单独安装与版本说明相符的官方桌面客户端。增强功能从独立入口启动，登录、项目和任务执行仍由官方客户端管理。首次使用前请阅读本机调试授权说明。授权期间，其他本机程序也可能访问窗口。请只在可信设备上使用。

以下是计划提供的安装包。每一版实际支持的系统、官方客户端版本、签名状态、安装和卸载步骤，会列在对应的发布说明里。

| 平台 | 安装包 |
| --- | --- |
| Fedora x86_64 | RPM |
| Ubuntu amd64 | DEB |
| macOS Apple Silicon | PKG |
| Windows 11 x64 | EXE |

发布后，请在 Releases 中选择对应的安装包并核对校验值。GitHub 自动生成的 Source code 压缩包只包含本仓库中的说明资料。使用安装包无需安装开发工具或自行编译。遇到系统拦截或版本不匹配，请停止安装，保留系统保护。

## 旧版用户

如果你用过 0.4.x 版 Codex Session Board 插件，旧更新入口已停止提供匿名更新。新版采用独立安装包。请保留旧数据，等这里的迁移说明发布后再操作。

## 反馈

请提供操作系统与架构、官方客户端版本、Enhancer 版本、复现步骤、预期和实际结果。问题会公开显示，提交前请移除账号信息、会话正文、密钥、个人路径和未脱敏的截图或日志。

本仓库用于产品说明、安装包发布和用户反馈。后续版本源码不公开。Codex session Enhancer 是第三方项目，与 OpenAI 无隶属关系。

## English

Codex session Enhancer adds a sidebar and session board to the official desktop client. See which sessions need a decision or review, leave notes for later, and keep track of work by project. The official client handles sign-in and task execution. Remote management is off by default and can be enabled per connection.

[Releases](https://github.com/HYBB-rash/codex-session-enhancer/releases) · [Report an issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)

**The first public installers are still being tested.** Keep using the official client for everyday work. Planned formats are RPM for Fedora x86_64, DEB for Ubuntu amd64, PKG for Apple Silicon Macs, and EXE for Windows 11 x64. Check each release for supported client versions, signatures and installation instructions.

Install the official client separately. The enhanced launcher requests local debugging access. Other processes on your device may be able to access the window during use. Only enable it on a trusted device.

If you used the 0.4.x plugin, keep your data and wait for migration instructions. The old updater no longer provides anonymous updates and cannot install the new packages. Remove sensitive details before filing a public issue.

This independent project is unaffiliated with OpenAI. The repository hosts documentation and downloads. The application source is private.
