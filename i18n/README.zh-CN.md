<div align="center">

<img src="../images/icon.png" alt="Yunatype 图标" width="96">

# Yunatype

### 更快地挑选字体。

适用于 Windows 和 Mac 的免费字体管理器

[日本語](../README.md) | [English](README.en.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![最新版本](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11 及以上](https://badgen.net/badge/macOS/11%2B/555555)
![免费](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[下载（最新版本）](https://github.com/yunatype/yunatype/releases/latest)** · [所有版本与更新记录](https://github.com/yunatype/yunatype/releases)

如果喜欢，欢迎点击右上角的 ⭐ **Star** 支持一下，这会是开发的很大动力。<br>
也欢迎在 X 上关注 [@hello_yuna_dev](https://x.com/hello_yuna_dev)。

<sub>Windows 10 / 11（64 位）· macOS 11（Big Sur）及以上（同时支持 Apple Silicon 和 Intel）</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Yunatype 的主界面。左侧是位置和字体集，右侧是用示例文字显示的字体列表">

</div>

想用的字体，只在用的时候快速启用（动态激活）。数万款字体无需安装到系统中即可管理。

不让系统变得臃肿，Photoshop 和 Illustrator 的字体菜单也保持清爽。查找、比较，然后直接拖放到设计软件的画布上。减少挑选字体的烦恼，让设计中的反复尝试更加轻松。

> [!NOTE]
> Yunatype 是一款免费软件（不公开源代码）。本仓库用于发布应用，以及接收问题反馈和咨询。安装一次之后，应用会自动更新到新版本（0.8.4 及以上）。

---

## 🚀 安装

1. 从 [Releases](https://github.com/yunatype/yunatype/releases/latest) 下载安装程序并安装。
   - Windows：`Yunatype_<版本>_x64-setup.exe`
   - macOS：`Yunatype_<版本>_universal.dmg`
   - 同一页面上的 `.sig`、`.tar.gz`、`latest.json` 是应用自动更新所用的文件，无需下载。
2. 启动 Yunatype，导入字体。
   - **整个文件夹**：点击左侧菜单中"**位置**"旁的 **＋**，选择存放字体的文件夹（本地、NAS、外置硬盘）。
   - **单个文件**：把字体文件或 zip 文件拖放到 Yunatype 窗口中，它们会进入 **Inbox**。
3. 找到字体后按 **Enter** 启用。也可以把列表中的字体拖放到设计软件的文档中。

如果安装过程中出现警告，请参阅[安装详情](#-安装详情)。

---

## ✨ 主要功能

- **无需将字体安装到系统**：只在使用期间启用字体，退出 Yunatype 时自动停用。不会复制到系统字体文件夹。
- **快速预览数万款字体**：读取本地、NAS、外置硬盘上的文件夹，可按名称、厂商、标签等查找。
- **与设计软件联动**：自动启用 Photoshop、Illustrator、Figma、Affinity 文档中使用的字体。还可以拖放字体来放置文字。
- **Google Fonts**（可选，默认关闭）：与你自己的字体显示在同一个列表中，只下载你启用的字体家族。
- **多语言与主题**：界面支持 14 种语言，主题有 5 种可选。
- **自动更新**：在后台下载新版本，并在没有使用字体时或退出 Yunatype 时完成更新。

---

## 💡 推荐的使用方式

开发者本人（YUNA）是这样使用的。

- **不在系统中安装字体，而是在 NAS 上建立字体库**：把字体集中放在 NAS 的文件夹中，再把该文件夹添加到 Yunatype 的“文件夹”。
- **只在需要时才引用**：只在使用期间启用需要的字体。即使字体在 NAS 上，Yunatype 也能保持快速运行。
- **外出时同样好用**：通过 Tailscale 等 VPN 连接到 NAS，在外面也能照常使用。

---

## 🧭 界面说明

| 区域 | 功能 |
|---|---|
| 左侧菜单 | 按所有字体、已启用字体、收藏、字体集、**位置**（Inbox、已添加的文件夹、Google Fonts）等筛选。点击"位置""字体集"的标题可以折叠 |
| 上方第一行 | "**示例文字 ▾**"：选择或修改列表中显示的示例文字 |
| 上方第二行 | **搜索框**、语言筛选、**显示**（☰ 列表 / ▦ 网格）、**Size**（文字大小）、⚙ 偏好设置 |
| 列表 | 每款字体显示名称和示例文字。单击选择，按 Space 显示大号预览 |

---

## 📖 使用方法

### 查找
- 在搜索框中输入字体名、PostScript 名称、厂商等，列表会即时筛选。按 **Enter** 可将输入的词确定为搜索条件（标签）。
- 输入时，列表上方会出现厂商、设计师、样式的候选项。用 **↓** 移到候选项，用 **← →** 选择，按 **Enter** 加入条件。
- 每按一次 **Esc**，就后退一步（候选项 → 选择 → 输入的文字 → 条件 → 语言筛选）。
- **语言筛选**：可按日文、简体中文、繁体中文、韩文、英文、拉丁字母字体、西里尔字母等筛选（可多选）。

### 查看
- **Space**：打开快速查看，显示大号预览、家族的全部字重、收录字符和详情。↑↓ 切换前后字体，←→ 切换字重。
- **比较**：选中多款字体后按 Space，可以并排比较（最多 4 款）。
- 示例文字可在"示例文字 ▾"中选择，或在输入框中输入修改。文字大小用 **Size** 按钮，列数用**显示**按钮调整。

### 使用
- **Enter**：启用（再按一次停用）。Ctrl+Enter（Mac 上为 ⌘+Enter）启用整个字体家族。
- 把列表中的字体拖放到设计软件的文档中，就会用该字体放置示例文字（参阅[与设计软件联动](#-与设计软件联动)）。
- 设计软件文档中使用的字体，在打开文档时自动启用，关闭时自动停用。

### 整理
- **Inbox**：把字体拖放到 Yunatype 窗口中，就会进入 **Inbox**。字体文件（`.ttf`、`.otf`、`.ttc`、`.otc`）和打包好的 **zip 文件**都可以。zip 文件会自动解压，其中的字体会与许可证等说明文件一起保存到 Inbox。移动到某个位置时，说明文件也会随字体一起移到同一个文件夹。喜欢的字体可以通过右键菜单中的"**移动到**"，或拖到左侧"位置"下的文件夹来移动。不需要的字体可以用"**删除**"移到回收站。在 Inbox 中也可以按 Delete 键（Mac 上为 ⌘+delete）删除。

  <img src="../images/import.gif" width="800" alt="把文件资源管理器中的字体文件拖放到 Yunatype 窗口，字体进入 Inbox，随后可直接拖放到 Photoshop 中使用">

- **收藏**（F）、**标签**（T）、**字体集**（用左侧菜单的 ＋ 创建，把字体拖进去即可添加）。

### 常用快捷键

| 按键 | 操作 |
|---|---|
| `/`、Ctrl+F | 移到搜索框 |
| ↑↓（W S） | 上下移动选择。在第一行按 ↑ 回到搜索框 |
| Space | 快速查看 |
| Enter | 启用 / 停用 |
| Ctrl+A | 全选 |
| Ctrl+↑↓ | 调整文字大小 |
| Ctrl+←→ | 调整列数（列表 ⇄ 网格） |
| E | 移到示例文字输入框 |
| Ctrl+W | 关闭窗口 |
| ? | 显示快捷键列表 |

在 Mac 上，请把 Ctrl 换成 ⌘。

> [!TIP]
> 关闭窗口并不会退出 Yunatype。它会常驻在 Windows 的系统托盘或 Mac 的菜单栏中继续运行，与设计软件的联动也会持续。点击图标即可重新打开窗口。要完全退出，请右键点击图标（Mac 上用双指点按），然后选择"**退出 Yunatype**"。

---

## 🎨 与设计软件联动

| 应用 | 首次设置 | 打开文档时自动启用 | 拖放放置文字 |
|---|---|---|---|
| Photoshop（Windows） | 无需（安装程序会安装扩展） | ○ | ○ |
| Photoshop（macOS） | 允许自动化（首次一次） | ○ | ○ |
| Illustrator（Windows） | 无需（安装程序会安装扩展） | ○ | ○ |
| Illustrator（macOS） | 安装扩展（首次一次） | ○ | ○ |
| Figma Desktop | 注册插件（首次一次） | ○（需要打开插件） | ○（需要打开插件） |
| Affinity（3.2 及以上） | 启用 MCP 服务器（首次一次） | ○ | ○ |

### 拖放到设计软件中放置文字

<img src="../images/drop.gif" width="800" alt="把 Yunatype 列表中的字体拖到 Photoshop 文档中，就会在拖放位置用该字体放置示例文字">

把列表中选中的字体拖放到上表中应用的文档里，就会在拖放的位置，用该字体放置列表中显示的示例文字。尚未启用的字体会自动启用。在字体生效之前，鼠标指针会显示为忙碌状态。用撤销（Ctrl+Z / ⌘+Z）可以删除放置的文字。

### Photoshop / Illustrator
打开文档时，会检测其中使用的字体并自动启用（关闭文档时，只自动停用这些字体）。

- Windows 上的 Photoshop、Illustrator：安装程序会自动安装扩展。
- macOS 上的 Photoshop：无需扩展。首次联动时，请在**系统设置 ＞ 隐私与安全性 ＞ 自动化**中，允许 Yunatype 控制 Adobe Photoshop。
- macOS 上的 Illustrator：首次使用时，在 Yunatype 的**偏好设置 ＞ 联动**中点击"重新安装 / 更新扩展"来安装扩展。
- 扩展无需打开面板，也会在后台运行。要确认连接状态，请打开应用菜单中的"**窗口 ＞ 扩展功能（Window ＞ Extensions）＞ Yunatype**"。

### Figma
使用 Figma Desktop 插件"Yunatype"。**仅首次**需要进行以下设置。

1. 打开 Yunatype 的**偏好设置 ＞ 联动**，在"Figma 桌面版插件联动"一栏点击**"打开插件文件夹"**（打开时会选中 `manifest.json`）。
2. 在 Figma Desktop 中选择 **Plugins ＞ Development ＞ Import plugin from manifest...**，然后选择第 1 步打开的文件夹中的 `manifest.json`（也可以把用该栏中"复制 manifest.json 路径"复制的路径粘贴到文件选择窗口）。
3. 点击偏好设置中**"外部 API 令牌"**旁的"复制"，粘贴到 Figma 插件界面中的令牌输入框并保存。

使用方法：
- 打开文档后运行插件（**Plugins ＞ Development ＞ Yunatype**；第二次起可用 Ctrl+Alt+P / ⌘+Option+P）。插件没有操作按钮，运行即可工作。文档中使用的字体里，Yunatype 中有的会自动启用。关闭插件时会停用。
- 在打开了插件的文档中，可以拖放选中的字体来放置文字。

### Affinity
Affinity（3.2 及以上）无需安装插件。

1. 在 Affinity 的设置中**启用 MCP 服务器**。
2. 重启 Affinity。

这样，在 Affinity 中打开的文档所用的字体就会自动启用（关闭文档时停用）。状态可以在 Yunatype 的**偏好设置 ＞ 联动**中查看。

---

## 📥 安装详情

| 系统 | 要下载的文件 | 备注 |
|---|---|---|
| Windows 10 / 11（64 位） | `Yunatype_<版本>_x64-setup.exe` | 安装程序也会安装 Photoshop、Illustrator 扩展 |
| macOS 11 及以上 | `Yunatype_<版本>_universal.dmg` | Apple Silicon 和 Intel 都能运行 |

两者都在 [Releases](https://github.com/yunatype/yunatype/releases/latest) 中。`.sig`、`.tar.gz`、`latest.json` 无需下载。各版本的更新内容也可以在同一个 [Releases](https://github.com/yunatype/yunatype/releases) 页面查看。

安装一次之后，应用会自动更新到新版本。如果你使用的是 0.8.3 或更早的版本，请手动安装一次新版本。

### Windows
1. 下载上表中的 `Yunatype_<版本>_x64-setup.exe`。
2. 运行下载的文件。选择语言，阅读并同意许可协议后即开始安装。

### macOS
1. 下载上表中的 `Yunatype_<版本>_universal.dmg`。
2. 打开下载的 dmg，在出现的窗口中把 `Yunatype` 拖到 `Applications`。

### 出现"Windows 已保护你的电脑"时
本应用没有代码签名（需要付费证书），因此首次运行时 Windows SmartScreen 可能会显示警告。

1. 在警告界面点击**"更多信息"**。
2. 点击**"仍要运行"**。

如果浏览器提示该文件"不常被下载"，也请选择"保留"继续。

### macOS 提示"无法打开"时
本应用未经 Apple 公证，因此首次打开时 macOS 可能会显示警告。提示文字因 macOS 版本而异，例如"无法验证开发者""Apple 无法验证……"等。

1. 在警告界面点击**"完成"**（或"好"），先关闭它。
2. 打开**系统设置 ＞ 隐私与安全性**，在界面下方的 Yunatype 项目中点击**"仍要打开"**。
3. 在再次出现的确认界面中点击**"打开"**。

在 macOS 12 及更早版本中，同样的按钮位于**系统偏好设置 ＞ 安全性与隐私 ＞ 通用**。

### 卸载
- Windows：在**设置 ＞ 应用**中卸载 Yunatype。
- macOS：把 `Applications` 中的 Yunatype 移到废纸篓。

无论哪种情况，添加到“位置”的文件夹中的字体都不会被删除。

> [!WARNING]
> 在 Windows 上卸载时，最后会询问是否彻底卸载。如果选择“是”，Inbox 中的字体和从 Google Fonts 下载的字体也会被删除。如需保留，请先用“移动到”将它们移到“位置”中的文件夹。

---

## 🛟 常见问题

- **已启用，但 Photoshop 等软件中不显示字体**：使用快速查看（Space）中**"详情"选项卡最下方的"诊断"**。它会检查 Windows 是否识别了该字体、是否有同名字体重复等。如果 Windows 已识别但仍不显示，重启 Photoshop 可能会解决。
- **导入了字体，但列表是空的**：导入完成后会自动显示。如果没有显示，请先退出 Yunatype 再重新启动（右键点击 Windows 系统托盘或 Mac 菜单栏中的图标即可退出）。
- **更新**：新版本在后台下载，并在没有使用字体时或退出 Yunatype 时完成更新。想立即更新，请点击通知中的"立即重启并更新"。
- **无法读取 NAS 上的字体**：请检查网络连接，以及能否访问该文件夹。
- **Figma 的黄色警告不消失**：在 Figma 的文件标签页中按一次 Ctrl+R（重新加载）。
- **Figma 插件显示"应用未启动"**：请启动 Yunatype（约 2 秒后会切换为已连接）。
- **在 Windows 上，同名字体只能用其中一个**：Windows 对字体家族名、字重、斜体都相同的字体只识别一个。把这类字体拖放到设计软件时，Yunatype 会提示你。请只启用你想用的那一个。

---

## 🔒 隐私

Yunatype 不会收集或发送你的姓名、邮箱地址、你拥有的字体名称或文件位置。设置和数据只保存在你的电脑中（Windows 为 `%LOCALAPPDATA%\Yunatype`，macOS 为 `~/Library/Application Support/Yunatype`）。与 Adobe 扩展、Figma 插件、Affinity 之间的通信只在你的电脑内部进行。

不过，以下情况会连接互联网。

- **使用统计**（为了了解哪些功能更常用）：每天一次，只发送以下内容：各功能的使用次数（搜索、快速查看、比较）、错误和崩溃的次数、字体数量以及是否有日文/简体中文字体（粗略区间）、Yunatype 版本、操作系统、界面语言、国家（来自系统的地区设置）、为每台设备随机分配的 ID、首次使用日期、Google Fonts 公开列表中字体家族名的使用次数。不会发送你拥有的字体名称、文件位置或任何可识别个人身份的信息。通信时，你的 IP 地址会传到服务器（服务器不保存）。
  - 在欧盟、英国、瑞士、韩国、巴西等需要事先同意的地区（无法判断地区时也一样），**在你同意之前不会发送**。在其他地区，会在显示通知卡片的第二天开始发送。
  - 你可以随时在**偏好设置 ＞ 隐私**中关闭。也可以在那里查看发送的内容、重置设备 ID、删除服务器上的数据。
- **开启 Google Fonts 时**（默认关闭）：为了获取字体列表（Google 的 `fonts.google.com`、GitHub 的 `google/fonts`）以及显示预览和下载（`fonts.googleapis.com`、`raw.githubusercontent.com`），会连接这些服务器。我们限制了连接间隔和并发连接数，以控制访问量。不会发送你的字体信息（会发送用于预览的文字）。关闭后不会连接。
- **检查更新**：启动时会向 GitHub 查询最新版本（此时你的 IP 地址会传到 GitHub）。可以在**偏好设置 ＞ 常规 ＞ 软件更新**中关闭"启动时检查更新"。

---

## 📄 许可

- **免费**使用。无论个人还是企业，都可以用于工作中的设计制作（也可以安装在公司电脑上）。
- 详情请参阅 [LICENSE](../LICENSE)（软件许可协议。以日文版为准，英文版为参考译文）。所用第三方软件的许可声明，可在应用的**偏好设置 ＞ 常规 ＞ 许可**中查看。

## 💬 问题反馈与咨询

请通过本 GitHub 仓库的 [Issues](https://github.com/yunatype/yunatype/issues) 提交。反馈问题时，请写明 Yunatype 版本、操作系统（Windows / macOS）版本以及重现步骤。

---

> 本译文借助 AI 完成。内容以[日文版](../README.md)为准。

Adobe、Photoshop、Illustrator 是 Adobe Inc. 的商标或注册商标，Figma 是 Figma, Inc. 的商标或注册商标，Windows 是 Microsoft Corporation 的商标或注册商标，macOS 是 Apple Inc. 的商标或注册商标。Affinity 等其他产品名称是各自公司的商标或注册商标。Yunatype 与这些公司没有合作关系，也未获得其认可。

Copyright (c) 2026 yunatype. All rights reserved.
