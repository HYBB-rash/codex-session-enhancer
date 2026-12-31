<div align="center">

<img src="assets/icon.png" width="80" height="80" alt="">

# Codex session Enhancer

**Codex 桌面版的跨项目会话看板**

不用挨个点开会话，就知道哪条在等你批准，哪条有了新回复。

**[🍎 Mac 下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-macos-arm64.pkg)　　[🪟 Windows 下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-windows-x64.exe)　　[🐧 Fedora 下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-linux-x86_64.rpm)　　[🐧 Ubuntu 下载](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-linux-x86_64.deb)**

[1.8.96 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.8.96-alpha.1) 仅供首次安装 · [旧版用户请暂缓升级](#旧版用户)

[核对客户端版本](#下载安装) · [Mac 提示“Apple 无法验证”？](#mac-首次安装) · [💬 反馈问题](https://github.com/HYBB-rash/codex-session-enhancer/issues) · [English](#english)

![Codex 会话看板。测试库迁移在等批准，退款修复和列表性能排查已有结果，支付回归测试仍在运行。](assets/board.png)

<sub>4 个项目 · 9 条会话 · 2 条在等你答复 · 2 条有新结果（演示数据）</sub>

</div>

## 👀 同时开着 9 条会话，先看哪条？

你让 Codex 在测试库跑一次迁移，切到商家后台去看订单列表为什么这么慢。等前端的改动看完了，回来一看，迁移还没开始。那条命令一直在等你批准。

Enhancer 把这些等你答复的会话放在侧栏最上面。点侧栏边上的 **›** 展开看板，就能一起看几个项目的进度。

🔴 **等你批准的，先处理。** 点「已阻塞」里的「在测试库执行迁移」，回到原会话核对命令，再决定要不要批准。支付回归测试还在跑，可以先不用管。

🟠 **两份改动，先审哪份？** 「待审阅」里能直接读到回复节选。一个改了列表查询，另一个修了重复退款。发版前，我会先点开退款那条，看看幂等校验加在了哪里。

📝 **今天做不完的，留张便利贴。** 退款率算完了，对账单还没到。把会话从「待审阅」拖到「待处理」，贴一句「等财务发来对账单，再核对跨月退款」。拿到对账单，点卡片就能接着做。

> 💡 只想看「商家后台」时，点左上角的「全部会话」切换项目。其他项目还有几条在等你、几条有新结果，看板上也能看到。

<a name="下载安装"></a>

## 📦 下载安装

先装好官方桌面客户端，按下表核对版本号。版本对不上就先别装 Enhancer，等[下次更新](https://github.com/HYBB-rash/codex-session-enhancer/releases)。

| 你的电脑 | 官方客户端版本 | 下载安装包 |
| --- | --- | --- |
| Mac，Apple Silicon，macOS 13.5 及以上 | `26.1218.102019` | [🍎 Mac · PKG](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-macos-arm64.pkg) |
| Windows 11 x64，普通用户 | Microsoft Store 的 OpenAI.Codex `26.1218.14179.0` | [🪟 Windows · EXE](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-windows-x64.exe) |
| Fedora x86_64 | `26.1218.51550` 或 `26.1218.102019` | [🐧 Fedora · RPM](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-linux-x86_64.rpm) |
| Ubuntu amd64 | `26.1218.51550` 或 `26.1218.102019` | [🐧 Ubuntu · DEB](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-linux-x86_64.deb) |

**下载后先[校验安装包](#怎么校验安装包)。** Mac 版没有 Developer ID 签名和 Apple 公证，Windows 版也未签名，系统可能会拦截。遇到恶意软件、文件损坏等警告，请停止安装。

这版只供试用。各平台登录后的完整流程、升级和回退还没测完，日常工作请继续用官方入口。

### Mac 首次安装

双击校验过的 PKG，按提示安装。在访达按 **⇧⌘G**，输入 `~/Applications` 回车，就能找到 **Codex session Enhancer**。

<details>
<summary>Mac 提示“Apple 无法验证”，或者找不到“仍要打开”</summary>

先关掉提示，保留下载的文件。若提示“将损坏电脑”“已检测到恶意软件”或“文件已损坏”，请停止安装。

如果只是 Apple 无法验证开发者或无法检查恶意软件，先按[校验步骤](#怎么校验安装包)核对文件。校验通过只说明文件与发布时一致。确定信任来源、愿意承担风险后，才考虑单独允许这一个安装包。

1. 打开 **系统设置 → 隐私与安全性**，往下找到「安全性」。
2. 核对文件名是 `codex-session-enhancer-1.8.96-macos-arm64.pkg`，点旁边的 **仍要打开**，在下一次提示中确认文件名，再点 **打开**。
3. 按钮通常只在尝试打开后的一小时内出现。超时后可以再双击一次校验过的 PKG，回到设置里查看。仍找不到就先停下，保留系统安全设置。单位管理的 Mac 请联系管理员。

[Apple 官方图解](https://support.apple.com/zh-cn/102445) · [关于一小时的限制](https://support.apple.com/zh-cn/guide/mac-help/mh40617/mac) · [反馈 Mac 安装问题](https://github.com/HYBB-rash/codex-session-enhancer/issues/new?title=%5BmacOS%5D+1.8.96+Alpha+1+%E9%A6%96%E6%AC%A1%E5%AE%89%E8%A3%85%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98&body=macOS+%E7%89%88%E6%9C%AC%E5%92%8C%E8%8A%AF%E7%89%87%E5%9E%8B%E5%8F%B7%0A%0A%E5%AE%98%E6%96%B9%E5%AE%A2%E6%88%B7%E7%AB%AF%E7%89%88%E6%9C%AC%0A%0A%E9%81%87%E5%88%B0%E9%97%AE%E9%A2%98%E7%9A%84%E6%AD%A5%E9%AA%A4%EF%BC%88%E4%B8%8B%E8%BD%BD%E3%80%81%E6%A0%A1%E9%AA%8C%E3%80%81%E6%89%93%E5%BC%80+PKG%E3%80%81%E5%AE%89%E8%A3%85%E6%88%96%E9%A6%96%E6%AC%A1%E5%90%AF%E5%8A%A8%EF%BC%89%0A%0A%E6%8F%90%E7%A4%BA%E5%8E%9F%E6%96%87%EF%BC%88%E8%AF%B7%E5%88%A0%E5%8E%BB%E5%A7%93%E5%90%8D%E3%80%81%E8%B7%AF%E5%BE%84%E3%80%81%E8%B4%A6%E5%8F%B7%E5%92%8C%E4%BC%9A%E8%AF%9D%E5%86%85%E5%AE%B9%EF%BC%89%0A)

</details>

<details>
<summary>Windows 和 Linux 安装后从哪里打开？</summary>

- **Windows** 用平时登录的账户双击 EXE，装好后在开始菜单里找 **Codex session Enhancer**。
- **Fedora / Ubuntu** 用系统的软件安装器打开 RPM 或 DEB，装好后在应用菜单里找 **Codex session Enhancer**。

</details>

### 🚀 第一次打开

1. 先登录官方客户端，确认能看到自己的 Codex 会话。保存工作后完全退出客户端，Mac 上按 **⌘Q**。
2. 打开 **Codex session Enhancer**。看到「在这台电脑上启用会话看板？」时，先读一下授权说明。
3. 只在可信的个人电脑上启用。**看板会打开本机调试端口，其他本机程序也可能无需认证就能访问窗口。** 接受这个风险再点「同意并启用」（Windows 点「是」）。不想授权可以取消，照常从官方入口打开。
4. 等官方窗口打开，点左侧栏右缘的 **›**，就能看到看板。点左上角的「全部会话」可以切换项目。

<a name="怎么校验安装包"></a>

## 🔍 怎么校验安装包

下载后先保留原文件名。Mac 用户把 PKG 放到「下载」文件夹，在终端运行下面这一行，看到文件名后面显示 `OK` 才继续。

```sh
cd ~/Downloads && echo 'e521987952633c6935968ce0a3caca2b572631c17dc52d5dd7f68bf118b75c03  codex-session-enhancer-1.8.96-macos-arm64.pkg' | shasum -a 256 -c
```

<details>
<summary>Windows、Fedora 和 Ubuntu 的校验方法</summary>

在下载目录打开终端，运行对应的命令。把结果和 [SHA256SUMS](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/SHA256SUMS) 里同名文件的整串数字和字母对一遍，大小写不影响结果。

Windows PowerShell

```powershell
Get-FileHash .\codex-session-enhancer-1.8.96-windows-x64.exe -Algorithm SHA256 | Format-List
```

Fedora

```sh
sha256sum codex-session-enhancer-1.8.96-linux-x86_64.rpm
```

Ubuntu

```sh
sha256sum codex-session-enhancer-1.8.96-linux-x86_64.deb
```

</details>

校验失败或结果不同，请停止安装。RPM 有项目签名，DEB 没有单独签名。[校验清单](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/SHA256SUMS) · [清单签名](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/SHA256SUMS.asc) · [项目公钥](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-signing-key.asc)

<a name="常见问题"></a>

## 💡 常见问题

<details>
<summary>能管理远程机器上的会话吗？</summary>

Windows 这版只支持本机 Codex 会话。Mac 和 Linux 上，先在 Codex 里连上设备，再到看板的「连接与同步」里按设备开启。默认关闭，远端不用另装 Enhancer。

</details>

### 怎么停用和卸载

先停用，保存工作并完全退出官方客户端，调试端口才会关闭。随后可以单独移除 Enhancer，保留官方客户端。

- **Mac** 按住 Option 打开 Enhancer，选「停用增强」。退出客户端后，从 `~/Applications` 移走 Enhancer。
- **Windows** 在开始菜单选「停用 Codex session Enhancer」。退出客户端后，从「已安装的应用」卸载。
- **Linux** 在应用菜单右键点 Enhancer，选「停用增强」。退出客户端后，用包管理器移除 `codex-session-enhancer`。

### 旧版用户

如果装过旧版，请保留原来的安装和数据，等迁移说明。0.4.x 的 Codex Session Board 插件已停止匿名更新，旧更新入口也装不了这版。

<a name="反馈"></a>

## 💬 反馈

[提交 Issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)。请写上系统、官方客户端和 Enhancer 版本，以及你做了什么、遇到了什么问题。这里的留言是公开的，发截图或日志前记得遮掉账号、会话内容、密钥和个人路径。

这是独立开发的第三方工具，与 OpenAI 无隶属关系。应用源码不公开。请下载上面的安装包，GitHub 自动生成的 Source code 压缩包只含公开说明资料。

## English

While you review a frontend change, a database migration in another project might be waiting for approval. Codex session Enhancer puts those requests at the top of the desktop sidebar. Open the board to preview replies across projects, return to the original session, or leave a note on a task you want to pick up later.

[Download 1.8.96 Alpha 1](https://github.com/HYBB-rash/codex-session-enhancer/releases/tag/v1.8.96-alpha.1) · [Check supported versions](#下载安装) · [Report an issue](https://github.com/HYBB-rash/codex-session-enhancer/issues)

**First installs only.** If you use an older version, including the 0.4.x plugin, keep your installation and data until migration instructions are available. The old updater cannot install this release.

<details>
<summary>Installation, local access and platform limits</summary>

Install the official app separately and check its version against the table above. Verify your installer against [SHA256SUMS](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/SHA256SUMS). The Windows and Mac installers are unsigned. The Mac package is also unnotarized. Stop if the version or checksum differs, or if you see an unexpected security warning.

Sign in to the official app, save your work and quit it completely. Open **Codex session Enhancer** from the Start menu on Windows 11 x64, the applications menu on Fedora x86_64 or Ubuntu amd64, or `~/Applications` on Mac.

The board uses a local debugging port. Other programs on your computer may be able to access the window without authentication. Only allow access on a personal computer you trust. Quit the official app completely to close the port. Click **›** on the right edge of the sidebar to open the board.

Windows supports local Codex sessions only. On Mac and Linux, remote management is off by default. To enable it for a connected device, open **Connections and sync**.

</details>

### Install on Mac

<details>
<summary>Apple Silicon, macOS 13.5 or later, official app 26.1218.102019</summary>

Save the [Mac package](https://github.com/HYBB-rash/codex-session-enhancer/releases/download/v1.8.96-alpha.1/codex-session-enhancer-1.8.96-macos-arm64.pkg) to Downloads with its original name. Run this check in Terminal.

```sh
cd ~/Downloads && echo 'e521987952633c6935968ce0a3caca2b572631c17dc52d5dd7f68bf118b75c03  codex-session-enhancer-1.8.96-macos-arm64.pkg' | shasum -a 256 -c
```

Continue only if you see `OK` and trust the source. A match confirms file integrity only. Stop if macOS reports malware, damage or a risk of harm to your Mac.

Double-click the PKG. If Apple only says it cannot verify the developer or check the package for malware, review [Apple’s instructions](https://support.apple.com/guide/mac-help/mh40617/mac). If you accept the risk, dismiss the alert, go to **System Settings → Privacy & Security**, check the filename and choose **Open Anyway** for this package. The button is available for about an hour after you try to open it. If it is still missing after you retry, stop and keep system protections enabled.

Once installed, quit the official app with **⌘Q**. In Finder, press **⇧⌘G**, enter `~/Applications` and open **Codex session Enhancer**.

</details>

Full signed-in workflows, upgrades and rollbacks are still being tested. Use the official app for everyday work.

This independent project is unaffiliated with OpenAI. This repository hosts documentation and downloads. The application source is private. Please remove personal details and session data before posting a public issue.
