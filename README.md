<div align="center">

<img src="assets/icon.png" width="80" height="80" alt="">

# Codex session Enhancer

**为 Codex 桌面版重新设计的原生会话侧栏**

哪条命令在等你批准，哪份改动可以审了，看一眼左边就知道。

**[🍎&nbsp;Mac&nbsp;下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-macos-arm64.pkg)　　[🪟&nbsp;Windows&nbsp;下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-windows-x64.exe)　　[🐧&nbsp;Fedora&nbsp;下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-linux-x86_64.rpm)　　[🐧&nbsp;Ubuntu&nbsp;下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-linux-x86_64.deb)**

[1.9.34 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.9.34-alpha.1) · [Windows 和 Linux 更新](#windows-和-linux-怎么更新)

[Mac 怎么更新](#mac-怎么更新) · [旧版迁移](#旧版用户) · [核对客户端版本](#下载安装)

[Mac 提示“Apple 无法验证”？](#mac-首次安装) · [💬 反馈问题](https://github.com/HYBB-rash/codex-session-enhancer/issues) · [English](#english)

<a name="demo"></a>

🎬 **36 秒演示**　·　🔊 点播放器的小喇叭打开音乐

</div>

https://github.com/user-attachments/assets/5af03f57-9cd7-40e8-abb7-3e65e77e3b80

<a name="原生侧栏"></a>

<img src="assets/sidebar.png" width="32%" align="left" alt="Enhancer 原生侧栏。9 条会话按状态分组，修复重复退款已置顶，当前正在看订单列表性能排查。">

### 👀 9 条会话，平时只用侧栏就够了

你正在审订单列表的改动。另一个项目里，Codex 要在测试库跑一条迁移命令，正等你批准。

我们把不同项目的会话放进同一个侧栏，按状态分成四组。**左边切换会话，右边照常看代码、回消息。**

🔴 **先看谁在等你。** 「已阻塞」排在最上面。点「在测试库执行迁移」，就回到原会话。核对完命令，再决定要不要批准。

📌 **把发版前必看的改动钉住。** 在「待审阅」里把「修复重复退款」置顶。就算又有几个任务跑完了，这条修复也还在组首。

🕓 **没空看，先放一放。** 把已经出结果的「核对本周退款率」拖到「待处理」。支付回归测试还在跑，留在底下的「进行中」。

切回订单列表，接着审刚才的改动。只想看「商家后台」时，点侧栏顶部的「全部会话」选项目，也可以选「跟随当前会话」。

<sub>侧栏与下方看板使用同一组演示数据，来自 4 个项目的 9 条会话。</sub>

<br clear="all">

<a name="展开看板"></a>

## 🗂️ 想把几份结果放在一起看，再展开看板

点侧栏右边的 **›**，同一批会话会在看板里展开。按 **Esc** 就能收回，回到刚才的对话。

![Codex 会话看板。测试库迁移在等批准，退款修复和列表性能排查已有结果，支付回归测试仍在运行。](assets/board.png)

🟠 **两份改动，先审哪份？** 「待审阅」里能直接读到回复节选。一边把订单列表的加载时间从 2.4 秒降到了 380 毫秒，另一边修了重复退款。发版前，我会先点开退款那条，看看幂等校验加在了哪里。

📝 **记下为什么要等。** 在刚才移到「待处理」的退款率会话上，贴一句「等财务发来对账单，再核对跨月退款」。下次在侧栏把鼠标移到这条会话的 ⓘ 上，也能看到这句话。

<a name="下载安装"></a>

## 📦 下载安装

先装好官方桌面客户端，按下表核对版本号。版本对不上就先别装 Enhancer，等[下次更新](https://github.com/HYBB-rash/codex-session-enhancer/releases)。

| 你的电脑 | 官方客户端版本 | 下载安装包 |
| --- | --- | --- |
| Mac，Apple Silicon，macOS 13.5 及以上 | `26.1218.102019` | [🍎 Mac · PKG](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-macos-arm64.pkg) |
| Windows 11 x64，普通用户 | Microsoft Store 的 OpenAI.Codex `26.1218.14179.0` | [🪟 Windows · EXE](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-windows-x64.exe) |
| Fedora x86_64 | `26.1218.51550` 或 `26.1218.102019` | [🐧 Fedora · RPM](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-linux-x86_64.rpm) |
| Ubuntu amd64 | `26.1218.51550` 或 `26.1218.102019` | [🐧 Ubuntu · DEB](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-linux-x86_64.deb) |

**下载后先[校验安装包](#怎么校验安装包)。** Mac 版没有 Developer ID 签名和 Apple 公证，Windows 版也未签名，系统可能会拦截。遇到恶意软件、文件损坏等警告，请停止安装。

**Alpha 试用版。** Windows、Fedora 和 Ubuntu 现在支持插件自动更新。这三个系统上已装过公开 Alpha 的用户，需要手动安装一次本版。以后兼容更新就绪后，只需完全退出 Codex，再从增强版入口启动。 Mac 1.9.11 起支持应用内更新，1.8.96 需手动迁移。请保留官方入口。

### Mac 首次安装

已经装过 1.8.96 的用户，请先按[旧版迁移说明](#旧版用户)备份并移走旧版。

双击校验过的 PKG，按提示安装。在访达按 **⇧⌘G**，输入 `~/Applications` 回车，就能找到 **Codex session Enhancer**。

<details>
<summary>Mac 提示“Apple 无法验证”，或者找不到“仍要打开”</summary>

先关掉提示，保留下载的文件。若提示“将损坏电脑”“已检测到恶意软件”或“文件已损坏”，请停止安装。

如果只是 Apple 无法验证开发者或无法检查恶意软件，先按[校验步骤](#怎么校验安装包)核对文件。校验通过只说明文件与发布时一致。确定信任来源、愿意承担风险后，才考虑单独允许这一个安装包。

1. 打开 **系统设置 → 隐私与安全性**，往下找到「安全性」。
2. 核对文件名是 `codex-session-enhancer-1.9.34-macos-arm64.pkg`，点旁边的 **仍要打开**，在下一次提示中确认文件名，再点 **打开**。
3. 按钮通常只在尝试打开后的一小时内出现。超时后可以再双击一次校验过的 PKG，回到设置里查看。仍找不到就先停下，保留系统安全设置。单位管理的 Mac 请联系管理员。

[Apple 官方图解](https://support.apple.com/zh-cn/102445) · [关于一小时的限制](https://support.apple.com/zh-cn/guide/mac-help/mh40617/mac) · [反馈 Mac 安装问题](https://github.com/HYBB-rash/codex-session-enhancer/issues/new?title=%5BmacOS%5D+1.9.34+Alpha+1+%E9%A6%96%E6%AC%A1%E5%AE%89%E8%A3%85%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98&body=macOS+%E7%89%88%E6%9C%AC%E5%92%8C%E8%8A%AF%E7%89%87%E5%9E%8B%E5%8F%B7%0A%0A%E5%AE%98%E6%96%B9%E5%AE%A2%E6%88%B7%E7%AB%AF%E7%89%88%E6%9C%AC%0A%0A%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%E7%9A%84%E6%AD%A5%E9%AA%A4%EF%BC%88%E4%B8%8B%E8%BD%BD%E3%80%81%E6%A0%A1%E9%AA%8C%E3%80%81%E6%89%93%E5%BC%80+PKG%E3%80%81%E5%AE%89%E8%A3%85%E6%88%96%E9%A6%96%E6%AC%A1%E5%90%AF%E5%8A%A8%EF%BC%89%0A%0A%E6%8F%90%E7%A4%BA%E5%8E%9F%E6%96%87%EF%BC%88%E8%AF%B7%E5%88%A0%E5%8E%BB%E5%A7%93%E5%90%8D%E3%80%81%E8%B7%AF%E5%BE%84%E3%80%81%E8%B4%A6%E5%8F%B7%E5%92%8C%E4%BC%9A%E8%AF%9D%E5%86%85%E5%AE%B9%EF%BC%89%0A)

</details>

### Windows 和 Linux 首装或手动升级

旧版公开 Alpha 如果没有更新功能，需要手动安装一次新版。保存工作并完全退出 Codex，备份重要数据，按上表下载同一系统的安装包，校验通过后再继续。用原来的账户和安装方式，保留插件数据，无需手动复制文件。

- **Windows 11** 用原来的普通用户双击 EXE，无需管理员权限。安装器会核对已有文件和快捷方式。安装完成后，从开始菜单打开 **Codex session Enhancer**。
- **Fedora / Ubuntu** 用系统软件安装器打开 RPM 或 DEB，选择安装或升级。也可以在下载目录执行下表中对应的一条命令。装好后，从应用菜单打开 **Codex session Enhancer**。

| 系统 | 在安装包所在目录运行 |
| --- | --- |
| Fedora | `sudo dnf install ./codex-session-enhancer-1.9.34-linux-x86_64.rpm` |
| Ubuntu | `sudo apt install ./codex-session-enhancer-1.9.34-linux-x86_64.deb` |

遇到签名异常、文件冲突或安装器拒绝覆盖时，请停下并保留原安装。内部试装版、0.4.x 插件请先保留原版和数据，暂缓迁移。

### 🚀 第一次打开

1. 先登录官方客户端，确认能看到自己的 Codex 会话。保存工作后完全退出客户端，Mac 上按 **⌘Q**。
2. 打开 **Codex session Enhancer**。Windows 和 Linux 首次会先询问是否关闭自动更新。想保持开启，请选「否」或「取消」。看到「在这台电脑上启用会话看板？」时，先读一下授权说明。
3. 只在可信的个人电脑上启用。**启用 Enhancer 会打开本机调试端口，其他本机程序也可能无需认证就能访问窗口。** 接受这个风险再点「同意并启用」（Windows 点「是」）。不想授权可以取消，照常从官方入口打开。
4. 窗口打开后，直接在左侧栏点会话标题，右边就能继续聊。想看回复节选或写便利贴时，再点侧栏右边的 **›**。

<a name="怎么校验安装包"></a>

## 🔍 怎么校验安装包

下载后先保留原文件名。Mac 用户把 PKG 放到「下载」文件夹，在终端运行下面这一行，看到文件名后面显示 `OK` 才继续。

```sh
cd ~/Downloads && echo '10c0a95023859a5dc3ad56370538bc85c0643341a091139fcb9e0ffb487814f0  codex-session-enhancer-1.9.34-macos-arm64.pkg' | shasum -a 256 -c
```

<details>
<summary>Windows、Fedora 和 Ubuntu 的校验方法</summary>

在下载目录打开终端，运行对应的命令。把结果和 [SHA256SUMS](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/SHA256SUMS) 里同名文件的整串数字和字母对一遍，大小写不影响结果。

Windows PowerShell

```powershell
Get-FileHash .\codex-session-enhancer-1.9.34-windows-x64.exe -Algorithm SHA256 | Format-List
```

Fedora

```sh
sha256sum codex-session-enhancer-1.9.34-linux-x86_64.rpm
```

Ubuntu

```sh
sha256sum codex-session-enhancer-1.9.34-linux-x86_64.deb
```

</details>

校验失败或结果不同，请停止安装。RPM 有项目签名，DEB 没有单独签名。[校验清单](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/SHA256SUMS) · [清单签名](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/SHA256SUMS.asc) · [项目公钥](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-signing-key.asc)

<a name="常见问题"></a>

## 💡 常见问题

<details>
<summary>能管理远程机器上的会话吗？</summary>

Windows 这版只支持本机 Codex 会话。Mac 和 Linux 上，先在 Codex 里连上设备，再到看板的「连接与同步」里按设备开启。默认关闭，远端不用另装 Enhancer。

</details>

### Windows 和 Linux 怎么更新

**自动更新默认开启。** 首次打开会单独询问是否关闭自动更新。要保持开启，Windows 选「否」，Linux 选「取消」。要关闭，Windows 选「是」，Linux 选「关闭自动更新」。随后出现的本机调试授权是另一个决定。

开启自动更新后，每次成功启动增强版时，Enhancer 会从 GitHub 检查同一 Alpha 通道的更新，下载兼容版本并验证签名。在更新菜单看到「已下载版本」或「更新已就绪」后，方便时保存工作，**完全退出 Codex，再从增强版入口启动**。无需手动同步备注或设置。官方客户端保持不变。

| 想查看实际插件版本、开关或手动更新 | 从这里进入 |
| --- | --- |
| Windows | 开始菜单 → **管理 Codex session Enhancer 更新** |
| Fedora / Ubuntu | 应用菜单右键点 Enhancer → **查看版本、授权与更新** |

看完授权状态后，可以查看插件版本、切换自动更新。想保留当前设置，Windows 选「否」，Linux 选「取消」。下一步可选「检查并更新」（Windows 点「是」），即使自动更新已关闭，也能为下次启动准备新版。关闭自动更新也会暂停已下载版本的自动切换。

系统软件列表可能仍显示安装包的版本，请以上述入口显示的插件版本为准。发布页出现新版本后，更新通道可能稍后才提供。遇到网络问题可稍后重试。若提示需要完整安装包，按上面的手动升级步骤操作。

Release 里的 `update-alpha.json` 和 `codex-session-enhancer-1.9.34-shared.gz` 供更新器使用，无需手动下载或打开。

### Mac 怎么更新

已安装 1.9.11 或后续版本的用户，请先保存工作，按 **⌘Q** 完全退出 Codex，再从 `~/Applications` 打开 **Codex session Enhancer**。它会自动检查 GitHub 上的新版 Alpha。发现新版会下载、验签、安装并重启。**以后通常不需要再下载 PKG**。系统安全策略或授权变化时，仍有可能需要你确认。

- 从 1.9.11 或 1.9.22 首次升级时，旧版可能没有下载提示。从 1.9.26 起，更新时会显示下载进度，遇到临时网络故障最多自动重试两次。失败时会提示原因，没有新版时不弹窗。
- 自动下载反复中断时，可以按下方 [旧版用户](#旧版用户) 的步骤手动升级。PKG 不会覆盖已安装的应用。
- Codex 还在运行时，Enhancer 会跳过这次检查。没有常驻检查服务。
- 清单暂时不可用或签名校验失败时，保留当前版本。下次完全退出 Codex 后再打开 Enhancer 即可重试。
- Release 里的 ZIP 和 `appcast-alpha.xml` 由更新器自动验证，无需手动打开。项目更新签名与 Apple 公证相互独立。

### 怎么停用和卸载

先停用，保存工作并完全退出官方客户端，调试端口才会关闭。随后可以单独移除 Enhancer，保留官方客户端。

- **Mac** 按住 Option 打开 Enhancer，选「停用增强」。退出客户端后，从 `~/Applications` 移走 Enhancer。
- **Windows** 在开始菜单选「停用 Codex session Enhancer」。退出客户端后，从「已安装的应用」卸载。
- **Linux** 在应用菜单右键点 Enhancer，选「停用增强」。退出客户端后，用包管理器移除 `codex-session-enhancer`。

### 旧版用户

**Mac 1.8.96** 没有更新器，需要手动安装一次带更新器的版本。

1. 保存工作并按 **⌘Q** 完全退出 Codex。备份增强应用和个人数据。
2. 在访达按 **⇧⌘G**，输入 `~/Applications`，只把旧的 **Codex session Enhancer.app** 移到备份目录。保留官方客户端和插件设置。
3. 回到 [Mac 首次安装](#mac-首次安装)，校验并安装本页的 PKG。需要恢复旧应用时先完全退出 Codex，移走新版，将备份的应用按原名放回原处。恢复应用不会撤销数据变动。

**Windows 和 Linux**　旧版公开 Alpha 请按[首装或手动升级](#windows-和-linux-首装或手动升级)操作。0.4.x 插件和内部试装版请保留原安装和数据，暂缓迁移。

### 这版测到了哪一步

此前在 Fedora 和 Windows 11 普通用户桌面上，用隔离数据和本机测试源连续完成了 1.9.32 → 1.9.33 → 1.9.34 两次升级。首次授权后，两次都只需正常退出并重新从增强版启动，备注、设置和授权保持不变。Fedora 测试副本还验证了更新文件损坏时恢复上一版。

这次试用要验证的是从公开 GitHub 下载更新。上述测试使用独立签名，未覆盖本批安装包从公开渠道升级、Ubuntu 桌面实测或各平台完整登录和回退流程。请保留官方入口。

<a name="反馈"></a>

## 💬 反馈

[提交 Issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)。请写上系统、官方客户端和 Enhancer 版本，以及你做了什么、遇到了什么问题。这里的留言是公开的，发截图或日志前记得遮掉账号、会话内容、密钥和个人路径。

这是独立开发的第三方工具，与 OpenAI 无隶属关系。应用源码不公开。请下载上面的安装包，GitHub 自动生成的 Source code 压缩包只含公开说明资料。

## English

We redesigned the session sidebar inside Codex Desktop. While you review a frontend change, a database migration in another project can show up at the top, waiting for approval. Click its title to check the command in the original conversation. Pin the refund fix you need to review before shipping, or drag a finished report aside for later. **You can do all of this in the [sidebar](#原生侧栏).**

The [full board](#展开看板) is optional. Open it to compare replies across projects or leave a note on a session. Press **Esc** to return to your conversation.

[Watch the 36-second demo](#demo) · [Download 1.9.34 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.9.34-alpha.1) · [Check supported versions](#下载安装) · [Report an issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)

**Alpha trial.** Windows, Fedora and Ubuntu now support automatic plugin updates. If you have an earlier public Alpha on one of these systems, install this package once. For future compatible updates, fully quit Codex and reopen it through Enhancer when the update is ready. Mac users on 1.9.11 or later can update in the app. Version 1.8.96 needs one manual installation.

<details>
<summary>Installation, local access and platform limits</summary>

Install the official app separately and check its version against the table above. Verify your installer against [SHA256SUMS](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/SHA256SUMS). The Windows and Mac installers are unsigned. The Mac package is also unnotarized. Stop if the version or checksum differs, or if you see an unexpected security warning.

Sign in to the official app, save your work and quit it completely. Open **Codex session Enhancer** from the Start menu on Windows 11 x64, the applications menu on Fedora x86_64 or Ubuntu amd64, or `~/Applications` on Mac.

Enabling Enhancer opens a local debugging port, even if you never open the board. Other programs on your computer may be able to access the window without authentication. Only allow access on a personal computer you trust. Quit the official app completely to close the port. To open the optional board, click **›** on the right edge of the sidebar.

Windows supports local Codex sessions only. On Mac and Linux, remote management is off by default. To enable it for a connected device, open **Connections and sync**.

</details>

### Install and update on Windows and Linux

If your public Alpha predates 1.9.34, install a full package once to get the updater. Use the same procedure if Enhancer requests a full installer. Save your work, fully quit Codex and back up important data. Keep internal trial builds and the 0.4.x plugin and their data in place until migration instructions are available.

- **Windows 11 x64** — Run the verified EXE as the same standard user. Leave the existing files and shortcuts in place. Open **Codex session Enhancer** from Start.
- **Fedora / Ubuntu** — Use the system software installer to install or upgrade the verified RPM or DEB. Open **Codex session Enhancer** from the applications menu.

Stop if the installer reports a conflict, refuses the upgrade or shows a signature error. Keep the official app available.

**Automatic updates are on by default.** At the one-time prompt to turn them off, choose **No** on Windows or **Cancel** on Linux to keep them on. Choose **Yes** on Windows or **Turn off automatic updates** on Linux to opt out. The local debugging prompt is separate.

With automatic updates on, Enhancer checks GitHub at startup for compatible Alpha updates and verifies their signatures. When an update is ready, **fully quit Codex and reopen it through Enhancer**. The official app stays unchanged. Your notes and settings stay in your account on this computer without any manual copying.

For the active plugin version, open **Manage Codex session Enhancer updates** in Start, or right-click the Linux launcher and select **Version, access and updates**. Your system may still show the original installer version. Dismiss the access information to view or change your update setting. Choose **No** on Windows or **Cancel** on Linux to leave it unchanged. The next prompt offers **Check and update** (**Yes** on Windows). This prepares the next launch even when automatic updates are off. Turning them off also pauses automatic installation of downloaded updates. A release may appear on GitHub before it reaches the Alpha channel.

### Install on Mac

<details>
<summary>Apple Silicon, macOS 13.5 or later, official app 26.1218.102019</summary>

**Upgrading from 1.8.96?** Quit Codex with **⌘Q**, back up the app and your data, then move only the old **Codex session Enhancer.app** out of `~/Applications` to your backup folder. Keep the official client and your settings.

Save the [Mac package](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.9.34-alpha.1/codex-session-enhancer-1.9.34-macos-arm64.pkg) to Downloads with its original name. Run this check in Terminal.

```sh
cd ~/Downloads && echo '10c0a95023859a5dc3ad56370538bc85c0643341a091139fcb9e0ffb487814f0  codex-session-enhancer-1.9.34-macos-arm64.pkg' | shasum -a 256 -c
```

Continue only if you see `OK` and trust the source. A match confirms file integrity only. Stop if macOS reports malware, damage or a risk of harm to your Mac.

Double-click the PKG. If Apple only says it cannot verify the developer or check the package for malware, review [Apple’s instructions](https://support.apple.com/guide/mac-help/mh40617/mac). If you accept the risk, dismiss the alert, go to **System Settings → Privacy & Security**, check the filename and choose **Open Anyway** for this package. The button is available for about an hour after you try to open it. If it is still missing after you retry, stop and keep system protections enabled.

Once installed, quit the official app with **⌘Q**. In Finder, press **⇧⌘G**, enter `~/Applications` and open **Codex session Enhancer**.

</details>

**Updating from 1.9.11 or later.** Quit Codex completely and open Enhancer from `~/Applications`. It checks GitHub for a newer Alpha, downloads and verifies the update, installs it and restarts. If Codex is still running, the check is skipped. The first update from 1.9.11 or 1.9.22 may run silently. Starting with 1.9.26, updates show download progress, retry temporary network errors up to twice and explain failures. If downloads keep failing, quit Codex, back up the app and your data, and move only the old Enhancer app out of ~/Applications before installing the verified PKG. An unavailable feed or failed signature check leaves your current version in place. The ZIP and `appcast-alpha.xml` are for the updater. No manual download is needed. macOS security settings can still require confirmation.

Earlier isolated tests on Fedora and Windows 11 used a local server and separate signing key. Both completed 1.9.32 → 1.9.33 → 1.9.34 with notes, settings and local access intact. These tests did not cover this public GitHub rollout, Ubuntu desktop use or full signed-in workflows and recovery on each platform. Keep the official app available.

This independent project is unaffiliated with OpenAI. This repository hosts documentation and downloads. The application source is private. Please remove personal details and session data before posting a public issue.
