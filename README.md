# Codex session Enhancer

**多个任务一起跑时，先看哪一个需要你。**

Codex session Enhancer 是一个独立开发的桌面增强工具。它为官方桌面客户端中的 Codex 会话提供侧栏和看板。需要你回答、批准或检查结果的会话会集中显示，其余任务可以继续运行。

[下载与更新记录](https://github.com/HYBB-rash/codex-session-enhancer/releases) · [Mac 提示“Apple 无法验证”？](#mac-首次安装) · [反馈问题](https://github.com/HYBB-rash/codex-session-enhancer/issues) · [English](#english)

> **首次安装测试版**　请在 [Releases](https://github.com/HYBB-rash/codex-session-enhancer/releases) 中选择标有 **Pre-release** 的 Alpha 版本。已有旧版的用户请保留原安装和数据，暂缓升级。日常工作请继续使用官方客户端。

## 可以怎么用

- **先处理等你的事。** 在侧栏查看已阻塞和待审阅的会话，点开后回到原会话处理。
- **给稍后再做的事留个提示。** 任务结束后，没空审阅的会话可以先搁置到待处理，给卡片写张便利贴。
- **按项目查看进展。** 看板按待处理、进行中、已阻塞和待审阅分组。需要时展开看板，平时收起，让出工作区。
- **管理远程会话。** 远程管理默认关闭。在 Codex 中连接设备后，可在看板的「连接与同步」里按设备开启。远端无需另装增强工具。

## 安装前

请先单独安装与版本说明相符的官方桌面客户端。增强功能从独立入口启动，登录、项目和任务执行仍由官方客户端管理。首次使用前请阅读本机调试授权说明。授权期间，其他本机程序也可能访问窗口。请只在可信设备上使用。

请先核对发布说明中的官方客户端版本，再按下表选择安装包。Alpha 版的 macOS 安装包未签名、未公证，Windows 安装包未签名。系统可能阻止安装或启动。

| 平台 | 安装包 |
| --- | --- |
| Fedora x86_64 | RPM |
| Ubuntu amd64 | DEB |
| macOS Apple Silicon | [PKG 下载与安装引导](#mac-首次安装) |
| Windows 11 x64 | EXE |

在发布页的 **Assets** 中下载安装包，用同页的 `SHA256SUMS` 核对文件。GitHub 自动生成的 Source code 压缩包只包含本仓库中的说明资料。使用安装包无需安装开发工具或自行编译。版本不匹配或遇到下文未列出的安全警告时，请停止安装。

## Mac 首次安装

[1.8.96 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.8.96-alpha.1) 需要 Apple Silicon 芯片、macOS 13.5 或更高版本，以及官方客户端 `26.1218.102019`。

[下载 1.8.96 Alpha 1 的 Mac 安装包](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-macos-arm64.pkg) · [查看 Apple 官方图解](https://support.apple.com/zh-cn/102445)

**1. 先核对下载的 PKG。** 这个版本未签名、未公证。若已看到“Apple 无法验证”，先关闭提示并保留文件。

<details>
<summary>展开校验步骤，复制一行命令就能核对</summary>

把安装包保存在“下载”文件夹，保留原文件名。按 **⌘ 空格**，搜索并打开“终端”，复制下面一行并按回车。它只读取文件，不会安装软件或修改安全设置。

```sh
cd ~/Downloads && echo 'e521987952633c6935968ce0a3caca2b572631c17dc52d5dd7f68bf118b75c03  codex-session-enhancer-1.8.96-macos-arm64.pkg' | shasum -a 256 -c
```

文件名后显示 **`OK`**，表示文件与[本次发布的校验清单](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/SHA256SUMS)一致。若看到 `FAILED` 或找不到文件，请停止，检查文件名和下载位置，必要时从本页重新下载并校验。

</details>

**2. 双击 PKG 后，你看到了什么？**

- **已经打开安装器** → 按提示安装，完成后跳到第 3 步。
- **“已检测到恶意软件”“将损坏电脑”或“文件已损坏”** → 停止安装。来源不明、校验未通过或提示与下文不符时也请停止。
- **仅提示“Apple 无法验证”或无法检查是否含有恶意软件** → 校验一致也不能证明软件安全。只有在信任来源并接受风险时，才考虑单独允许打开这个 PKG。

若你决定继续处理“无法验证”的提示，请保留系统安全保护，只操作这个文件。

1. 关闭提示，打开 **苹果菜单 → 系统设置 → 隐私与安全性**，向下滚动到 **安全性**。
2. 确认被拦截的是 `codex-session-enhancer-1.8.96-macos-arm64.pkg`，点它旁边的 **仍要打开**。
3. 若再次提示，核对文件名后点 **打开**，按系统提示验证身份并完成安装。部分系统会先显示“打开”，再要求确认“仍要打开”。

<details>
<summary>找不到“仍要打开”按钮？</summary>

先确认已经双击过这个 PKG。按 [Apple 的说明](https://support.apple.com/zh-cn/guide/mac-help/mh40617/mac)，按钮通常只在尝试打开后的一小时内可用。若已超时，重新双击核对过的 PKG，再回到设置。仍然没有按钮时，请停止安装。受管理的设备请联系管理员。

[反馈 Mac 安装问题](https://github.com/HYBB-rash/codex-session-enhancer/issues/new?title=%5BmacOS%5D+1.8.96+Alpha+1+%E9%A6%96%E6%AC%A1%E5%AE%89%E8%A3%85%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98&body=macOS+%E7%89%88%E6%9C%AC%E5%92%8C%E8%8A%AF%E7%89%87%E5%9E%8B%E5%8F%B7%0A%0A%E5%AE%98%E6%96%B9%E5%AE%A2%E6%88%B7%E7%AB%AF%E7%89%88%E6%9C%AC%0A%0A%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%E7%9A%84%E6%AD%A5%E9%AA%A4%EF%BC%88%E4%B8%8B%E8%BD%BD%E3%80%81%E6%A0%A1%E9%AA%8C%E3%80%81%E6%89%93%E5%BC%80+PKG%E3%80%81%E5%AE%89%E8%A3%85%E6%88%96%E9%A6%96%E6%AC%A1%E5%90%AF%E5%8A%A8%EF%BC%89%0A%0A%E6%8F%90%E7%A4%BA%E5%8E%9F%E6%96%87%EF%BC%88%E8%AF%B7%E5%88%A0%E5%8E%BB%E5%A7%93%E5%90%8D%E3%80%81%E8%B7%AF%E5%BE%84%E3%80%81%E8%B4%A6%E5%8F%B7%E5%92%8C%E4%BC%9A%E8%AF%9D%E5%86%85%E5%AE%B9%EF%BC%89%0A)。反馈内容公开，请隐去账号、个人路径、密钥和会话内容。

</details>

**3. 打开会话看板。** 安装完成后，先登录官方客户端，确认能看到 Codex 会话。保存工作并按 **⌘Q** 完全退出。在访达按 **⇧⌘G**，输入 `~/Applications` 并回车，双击 **Codex session Enhancer**。

看到“在这台电脑上启用会话看板？”时，请阅读本机调试端口的风险说明。其他本机程序可能无需认证就能访问窗口。请只在可信的个人设备上使用，理解并接受风险后再点 **同意并启用**。官方窗口打开后，点左侧栏右缘的 **›**，能展开会话看板就说明启用成功。

## 旧版用户

如果你用过 0.4.x 版 Codex Session Board 插件，旧更新入口已停止提供匿名更新。新版采用独立安装包。请保留旧数据，等这里的迁移说明发布后再操作。

## 反馈

请提供操作系统与架构、官方客户端版本、Enhancer 版本、复现步骤、预期和实际结果。问题会公开显示，提交前请移除账号信息、会话正文、密钥、个人路径和未脱敏的截图或日志。

本仓库用于产品说明、安装包发布和用户反馈。后续版本源码不公开。Codex session Enhancer 是第三方项目，与 OpenAI 无隶属关系。

## English

Codex session Enhancer adds a sidebar and session board to the official desktop client. See which sessions need a decision or review, leave notes for later, and keep track of work by project. The official client handles sign-in and task execution. Remote management is off by default and can be enabled per connection.

[Releases](https://github.com/HYBB-rash/codex-session-enhancer/releases) · [Mac installation help](#install-on-mac) · [Report an issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)

**The Alpha is for first installs only.** Look for the **Pre-release** label in Releases. Keep your existing installation and data if you already use an earlier version. Use the official client for everyday work.

Check the required official client version in the release notes. Under **Assets**, choose RPM for Fedora x86_64, DEB for Ubuntu amd64, PKG for Apple Silicon Macs, or EXE for Windows 11 x64. Verify the download against `SHA256SUMS`. The macOS and Windows Alpha installers are unsigned, and the Mac package is unnotarized. Stop if the client version does not match or if you see a security warning other than the one described below.

Install the official client separately. The enhanced launcher requests local debugging access. Other processes on your device may be able to access the window during use. Only enable it on a trusted device.

If you used the 0.4.x plugin, keep your data and wait for migration instructions. The old updater no longer provides anonymous updates and cannot install the new packages. Remove sensitive details before filing a public issue.

This independent project is unaffiliated with OpenAI. The repository hosts documentation and downloads. The application source is private.

### Install on Mac

[1.8.96 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.8.96-alpha.1) requires Apple Silicon, macOS 13.5 or later and official client `26.1218.102019`. Save the [Mac installer](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-macos-arm64.pkg) to Downloads with its original name. Run this read-only check in Terminal.

```sh
cd ~/Downloads && echo 'e521987952633c6935968ce0a3caca2b572631c17dc52d5dd7f68bf118b75c03  codex-session-enhancer-1.8.96-macos-arm64.pkg' | shasum -a 256 -c
```

Continue only if the result is **`OK`** and you trust this release. A match confirms the file is unchanged. It does not establish safety. **Stop if macOS reports malware, damage or a risk of harm to your Mac.**

1. Double-click the PKG. If Installer opens, follow its prompts.
2. If Apple only reports that it cannot verify the package or developer, or cannot check for malware, decide whether to accept the risk of this unsigned, unnotarized package. To proceed, dismiss the alert with **Done**. Go to **System Settings → Privacy & Security → Security**. Verify the exact PKG name, choose **Open Anyway** and confirm when prompted. Follow the installation steps.
3. If **Open Anyway** is missing, see [Apple’s guide](https://support.apple.com/guide/mac-help/mh40617/mac) for the one-hour window. If it expired, try opening the verified PKG again. If the option is still missing, stop and check with your administrator. Keep system protections enabled.
4. Sign in to the official client, save your work and quit with **⌘Q**. In Finder, press **⇧⌘G**, enter `~/Applications` and open **Codex session Enhancer**. Review the local debugging warning. Choose **Agree and enable** only if you accept the risk. Click **›** on the right edge of the task sidebar to open the board.
