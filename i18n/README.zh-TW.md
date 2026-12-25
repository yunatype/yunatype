<div align="center">

<img src="../images/icon.png" alt="Yunatype 圖示" width="96">

# Yunatype

### 更快挑選字型。

適用於 Windows 與 Mac 的免費字型管理工具

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![最新版本](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11 以上](https://badgen.net/badge/macOS/11%2B/555555)
![免費](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[下載（最新版本）](https://github.com/yunatype/yunatype/releases/latest)** · [所有版本與更新紀錄](https://github.com/yunatype/yunatype/releases)

如果喜歡，歡迎按下右上角的 ⭐ **Star** 支持我們，這會是開發的一大動力。<br>
也歡迎在 X 上追蹤 [@hello_yuna_dev](https://x.com/hello_yuna_dev)。

<sub>Windows 10 / 11（64 位元）· macOS 11（Big Sur）以上（同時支援 Apple Silicon 與 Intel）</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Yunatype 的主畫面。左側是位置與字型集，右側是以範例文字顯示的字型清單">

</div>

想用的字型，只在使用時快速啟用（動態啟用）。數萬款字型不必安裝到作業系統也能管理。

不讓系統變得笨重，Photoshop 與 Illustrator 的字型選單也保持清爽。搜尋、比較，再直接拖放到設計軟體的畫布上。減少挑選字型的壓力，讓設計中的反覆嘗試更加輕鬆。

> [!NOTE]
> Yunatype 是可免費使用的軟體（不公開原始碼）。本儲存庫用於發布應用程式，以及接收問題回報與諮詢。安裝一次之後，應用程式會自動更新到新版本（0.8.4 以上）。

---

## 🚀 安裝

1. 從 [Releases](https://github.com/yunatype/yunatype/releases/latest) 下載安裝程式並安裝。
   - Windows：`Yunatype_<版本>_x64-setup.exe`
   - macOS：`Yunatype_<版本>_universal.dmg`
   - 同一頁面上的 `.sig`、`.tar.gz`、`latest.json` 是應用程式自動更新使用的檔案，不需要下載。
2. 啟動 Yunatype，匯入字型。
   - **整個資料夾**：按一下左側選單「**位置**」旁的 **＋**，選擇存放字型的資料夾（本機、NAS、外接硬碟）。
   - **單一檔案**：將字型檔或 zip 檔拖放到 Yunatype 視窗，就會放入 **Inbox**。
3. 找到字型後按 **Enter** 啟用。也可以把清單中的字型拖放到設計軟體的文件中。

如果安裝過程中出現警告，請參閱[安裝詳細資訊](#-安裝詳細資訊)。

---

## ✨ 主要功能

- **不必將字型安裝到作業系統**：只在使用期間啟用字型，結束 Yunatype 時自動停用。不會複製到系統的字型資料夾。
- **快速預覽數萬款字型**：讀取本機、NAS、外接硬碟上的資料夾，可依名稱、廠商、標籤等搜尋。
- **與設計軟體連動**：自動啟用 Photoshop、Illustrator、Figma、Affinity 文件中使用的字型。也可以拖放字型來放置文字。
- **Google Fonts**（選用，預設關閉）：與你擁有的字型列在同一個清單中，只下載你啟用的字型家族。
- **多語言與主題**：介面支援 14 種語言，主題有 5 種可選。
- **自動更新**：在背景下載新版本，並在沒有使用字型時或結束 Yunatype 時完成更新。

---

## 💡 建議的使用方式

開發者本人（YUNA）是這樣使用的。

- **不在系統中安裝字型，而是在 NAS 上建立字型庫**：把字型集中放在 NAS 的資料夾中，再把該資料夾加入 Yunatype 的「資料夾」。
- **只在需要時才參照**：只在使用期間啟用需要的字型。即使字型在 NAS 上，Yunatype 也能保持快速運作。
- **外出時同樣好用**：透過 Tailscale 等 VPN 連線到 NAS，在外面也能照常使用。

---

## 🧭 畫面說明

| 區域 | 功能 |
|---|---|
| 左側選單 | 依所有字型、已啟用的字型、我的最愛、字型集、**位置**（Inbox、已新增的資料夾、Google Fonts）等篩選。按一下「位置」「字型集」的標題即可摺疊 |
| 上方第一列 | 「**範例文字 ▾**」：選擇或修改清單中顯示的範例文字 |
| 上方第二列 | **搜尋欄**、語言篩選、**顯示**（☰ 清單 / ▦ 格狀）、**Size**（文字大小）、⚙ 偏好設定 |
| 清單 | 每款字型顯示名稱與範例文字。按一下選取，按 Space 顯示大型預覽 |

---

## 📖 使用方法

### 搜尋
- 在搜尋欄輸入字型名稱、PostScript 名稱、廠商等，清單會即時篩選。按 **Enter** 可將輸入的字詞確定為搜尋條件（標籤）。
- 輸入時，清單上方會出現廠商、設計師、樣式的候選項目。用 **↓** 移到候選項目，用 **← →** 選擇，按 **Enter** 加入條件。
- 每按一次 **Esc**，就會退回一個步驟（候選項目 → 選取 → 輸入的文字 → 條件 → 語言篩選）。
- **語言篩選**：可依日文、簡體中文、繁體中文、韓文、英文、拉丁字母字型、西里爾字母等篩選（可複選）。

### 檢視
- **Space**：開啟快速查看，顯示大型預覽、家族的所有字重、收錄字元與詳細資料。↑↓ 切換前後字型，←→ 切換字重。
- **比較**：選取多款字型後按 Space，即可並排比較（最多 4 款）。
- 範例文字可從「範例文字 ▾」選擇，或在輸入欄輸入修改。文字大小用 **Size** 按鈕，欄數用**顯示**按鈕調整。

### 使用
- **Enter**：啟用（再按一次停用）。Ctrl+Enter（Mac 為 ⌘+Enter）啟用整個字型家族。
- 把清單中的字型拖放到設計軟體的文件中，就會以該字型放置範例文字（請參閱[與設計軟體連動](#-與設計軟體連動)）。
- 設計軟體文件中使用的字型，會在開啟文件時自動啟用，關閉時自動停用。

### 整理
- **Inbox**：把字型拖放到 Yunatype 視窗，就會放入 **Inbox**。字型檔（`.ttf`、`.otf`、`.ttc`、`.otc`）或打包好的 **zip 檔**都可以。zip 檔會自動解壓縮，其中的字型會與授權等說明檔案一起儲存到 Inbox。移動到某個位置時，說明檔案也會隨字型一起移到同一個資料夾。喜歡的字型可以用右鍵選單的「**移動到**」，或拖到左側「位置」下的資料夾來移動。不需要的字型可以用「**刪除**」移到資源回收筒。在 Inbox 中也可以按 Delete 鍵（Mac 為 ⌘+delete）刪除。

  <img src="../images/import.gif" width="800" alt="將檔案總管中的字型檔拖放到 Yunatype 視窗，字型進入 Inbox，接著可直接拖放到 Photoshop 中使用">

- **我的最愛**（F）、**標籤**（T）、**字型集**（用左側選單的 ＋ 建立，把字型拖進去即可加入）。

### 常用快速鍵

| 按鍵 | 操作 |
|---|---|
| `/`、Ctrl+F | 移到搜尋欄 |
| ↑↓（W S） | 上下移動選取。在第一列按 ↑ 回到搜尋欄 |
| Space | 快速查看 |
| Enter | 啟用 / 停用 |
| Ctrl+A | 全選 |
| Ctrl+↑↓ | 調整文字大小 |
| Ctrl+←→ | 調整欄數（清單 ⇄ 格狀） |
| E | 移到範例文字輸入欄 |
| Ctrl+W | 關閉視窗 |
| ? | 顯示快速鍵清單 |

在 Mac 上，請將 Ctrl 換成 ⌘。

> [!TIP]
> 關閉視窗並不會結束 Yunatype。它會常駐在 Windows 的系統匣或 Mac 的選單列中繼續運作，與設計軟體的連動也會持續。按一下圖示即可重新開啟視窗。若要完全結束，請在圖示上按右鍵（Mac 為兩指按一下），然後選擇「**結束 Yunatype**」。

---

## 🎨 與設計軟體連動

| 應用程式 | 首次設定 | 開啟文件時自動啟用 | 拖放放置文字 |
|---|---|---|---|
| Photoshop（Windows） | 不需要（安裝程式會安裝擴充功能） | ○ | ○ |
| Photoshop（macOS） | 允許自動化（首次一次） | ○ | ○ |
| Illustrator（Windows） | 不需要（安裝程式會安裝擴充功能） | ○ | ○ |
| Illustrator（macOS） | 安裝擴充功能（首次一次） | ○ | ○ |
| Figma Desktop | 註冊外掛程式（首次一次） | ○（需開啟外掛程式） | ○（需開啟外掛程式） |
| Affinity（3.2 以上） | 啟用 MCP 伺服器（首次一次） | ○ | ○ |

### 拖放到設計軟體中放置文字

<img src="../images/drop.gif" width="800" alt="將 Yunatype 清單中的字型拖到 Photoshop 文件中，就會在拖放位置以該字型放置範例文字">

把清單中選取的字型拖放到上表中應用程式的文件裡，就會在拖放的位置，以該字型放置清單中顯示的範例文字。尚未啟用的字型會自動啟用。在字型套用完成之前，滑鼠游標會顯示為忙碌狀態。使用復原（Ctrl+Z / ⌘+Z）即可刪除放置的文字。

### Photoshop / Illustrator
開啟文件時，會偵測其中使用的字型並自動啟用（關閉文件時，只會自動停用這些字型）。

- Windows 上的 Photoshop、Illustrator：安裝程式會自動安裝擴充功能。
- macOS 上的 Photoshop：不需要擴充功能。首次連動時，請在**系統設定 ＞ 隱私權與安全性 ＞ 自動化**中，允許 Yunatype 控制 Adobe Photoshop。
- macOS 上的 Illustrator：首次使用時，在 Yunatype 的**偏好設定 ＞ 連動**中按一下「重新安裝／更新擴充功能」來安裝擴充功能。
- 擴充功能不需要開啟面板，也會在背景運作。若要確認連線狀態，請開啟應用程式選單中的「**視窗 ＞ 擴充功能（Window ＞ Extensions）＞ Yunatype**」。

### Figma
使用 Figma Desktop 外掛程式「Yunatype」。**僅第一次**需要進行以下設定。

1. 開啟 Yunatype 的**偏好設定 ＞ 連動**，在「Figma 桌面版外掛程式連動」一欄按一下**「開啟外掛程式資料夾」**（開啟時會選取 `manifest.json`）。
2. 在 Figma Desktop 中選擇 **Plugins ＞ Development ＞ Import plugin from manifest...**，然後選擇步驟 1 開啟的資料夾中的 `manifest.json`（也可以將用該欄的「複製 manifest.json 路徑」複製的路徑，貼到檔案選擇視窗）。
3. 按一下偏好設定中**「外部 API 權杖」**旁的「複製」，貼到 Figma 外掛程式畫面中的權杖輸入欄並儲存。

使用方法：
- 開啟文件後執行外掛程式（**Plugins ＞ Development ＞ Yunatype**；第二次起可用 Ctrl+Alt+P / ⌘+Option+P）。外掛程式沒有操作按鈕，執行後就會運作。文件中使用的字型中，Yunatype 有的會自動啟用。關閉外掛程式時會停用。
- 在開啟外掛程式的文件中，可以拖放選取的字型來放置文字。

### Affinity
Affinity（3.2 以上）不需要安裝外掛程式。

1. 在 Affinity 的設定中**啟用 MCP 伺服器**。
2. 重新啟動 Affinity。

這樣，Affinity 中開啟的文件所使用的字型就會自動啟用（關閉文件時停用）。狀態可以在 Yunatype 的**偏好設定 ＞ 連動**中確認。

---

## 📥 安裝詳細資訊

| 作業系統 | 要下載的檔案 | 備註 |
|---|---|---|
| Windows 10 / 11（64 位元） | `Yunatype_<版本>_x64-setup.exe` | 安裝程式也會安裝 Photoshop、Illustrator 擴充功能 |
| macOS 11 以上 | `Yunatype_<版本>_universal.dmg` | Apple Silicon 與 Intel 皆可執行 |

兩者都在 [Releases](https://github.com/yunatype/yunatype/releases/latest) 中。`.sig`、`.tar.gz`、`latest.json` 不需要下載。各版本的變更內容也可以在同一個 [Releases](https://github.com/yunatype/yunatype/releases) 頁面確認。

安裝一次之後，應用程式會自動更新到新版本。如果你使用的是 0.8.3 或更早的版本，請手動安裝一次新版本。

### Windows
1. 下載上表中的 `Yunatype_<版本>_x64-setup.exe`。
2. 執行下載的檔案。選擇語言，閱讀並同意授權合約後即開始安裝。

### macOS
1. 下載上表中的 `Yunatype_<版本>_universal.dmg`。
2. 開啟下載的 dmg，在出現的視窗中將 `Yunatype` 拖到 `Applications`。

### 出現「Windows 已保護您的電腦」時
本應用程式沒有程式碼簽章（需要付費憑證），因此第一次執行時，Windows SmartScreen 可能會顯示警告。

1. 在警告畫面按一下**「其他資訊」**。
2. 按一下**「仍要執行」**。

如果瀏覽器提示該檔案「不常被下載」，也請選擇「保留」繼續。

### macOS 顯示「無法打開」時
本應用程式未經 Apple 公證，因此第一次開啟時，macOS 可能會顯示警告。顯示的文字會因 macOS 版本而不同，例如「無法驗證開發者」「Apple 無法驗證……」等。

1. 在警告畫面按一下**「完成」**（或「好」），先將它關閉。
2. 開啟**系統設定 ＞ 隱私權與安全性**，在畫面下方的 Yunatype 項目中按一下**「強制打開」**。
3. 在再次出現的確認畫面中按一下**「打開」**。

在 macOS 12 及更早版本中，同樣的按鈕位於**系統偏好設定 ＞ 安全性與隱私權 ＞ 一般**。

### 解除安裝
- Windows：在**設定 ＞ 應用程式**中解除安裝 Yunatype。
- macOS：將 `Applications` 中的 Yunatype 移到垃圾桶。

無論哪一種情況，新增到「位置」的資料夾中的字型都不會被刪除。

> [!WARNING]
> 在 Windows 上解除安裝時，最後會詢問是否徹底解除安裝。如果選擇「是」，Inbox 中的字型和從 Google Fonts 下載的字型也會被刪除。如需保留，請先用「移動到」將它們移到「位置」中的資料夾。

---

## 🛟 疑難排解

- **已啟用，但 Photoshop 等軟體中沒有顯示字型**：使用快速查看（Space）中**「詳細資料」分頁最下方的「診斷」**。它會檢查 Windows 是否辨識該字型、是否有同名字型重複等。如果 Windows 已辨識但仍不顯示，重新啟動 Photoshop 可能會解決。
- **匯入了字型，但清單是空的**：匯入完成後會自動顯示。如果沒有顯示，請先結束 Yunatype 再重新啟動（在 Windows 系統匣或 Mac 選單列的圖示上按右鍵即可結束）。
- **更新**：新版本會在背景下載，並在沒有使用字型時或結束 Yunatype 時完成更新。若想立即更新，請按一下通知中的「立即重新啟動並更新」。
- **無法讀取 NAS 上的字型**：請檢查網路連線，以及能否存取該資料夾。
- **Figma 的黃色警告不會消失**：在 Figma 的檔案分頁中按一次 Ctrl+R（重新載入）。
- **Figma 外掛程式顯示「應用程式未啟動」**：請啟動 Yunatype（約 2 秒後會切換為已連線）。
- **在 Windows 上，同名字型只能使用其中一個**：Windows 對字型家族名稱、字重、斜體都相同的字型只會辨識一個。將這類字型拖放到設計軟體時，Yunatype 會提醒你。請只啟用你想使用的那一個。

---

## 🔒 隱私權

Yunatype 不會收集或傳送你的姓名、電子郵件地址、你擁有的字型名稱或檔案位置。設定與資料只會儲存在你的電腦中（Windows 為 `%LOCALAPPDATA%\Yunatype`，macOS 為 `~/Library/Application Support/Yunatype`）。與 Adobe 擴充功能、Figma 外掛程式、Affinity 之間的通訊，只在你的電腦內部進行。

不過，以下情況會連線到網際網路。

- **使用統計**（為了了解哪些功能較常使用）：每天一次，只傳送以下內容：各功能的使用次數（搜尋、快速查看、比較）、錯誤與當機的次數、字型數量以及是否有日文/簡體中文字型（大略區間）、Yunatype 版本、作業系統、介面語言、國家（來自作業系統的地區設定）、為每台裝置隨機指派的 ID、首次使用日期、Google Fonts 公開清單中字型家族名稱的使用次數。不會傳送你擁有的字型名稱、檔案位置或任何可識別個人身分的資訊。連線時，你的 IP 位址會傳到伺服器（伺服器不會儲存）。
  - 在歐盟、英國、瑞士、韓國、巴西等需要事先同意的地區（無法判斷地區時也一樣），**在你同意之前不會傳送**。在其他地區，會在顯示通知卡片的隔天開始傳送。
  - 你可以隨時在**偏好設定 ＞ 隱私權**中關閉。也可以在那裡確認傳送的內容、重設裝置 ID、刪除伺服器上的資料。
- **開啟 Google Fonts 時**（預設關閉）：為了取得字型清單（Google 的 `fonts.google.com`、GitHub 的 `google/fonts`）以及顯示預覽與下載（`fonts.googleapis.com`、`raw.githubusercontent.com`），會連線到這些伺服器。我們限制了連線間隔與同時連線數，以控制存取量。不會傳送你的字型資訊（會傳送用於預覽的文字）。關閉後不會連線。
- **檢查更新**：啟動時會向 GitHub 查詢最新版本（此時你的 IP 位址會傳到 GitHub）。可以在**偏好設定 ＞ 一般 ＞ 軟體更新**中關閉「啟動時檢查更新」。

---

## 📄 授權

- **免費**使用。無論個人或企業，都可以用於工作上的設計製作（也可以安裝在公司電腦上）。
- 詳情請參閱 [LICENSE](../LICENSE)（軟體授權合約。以日文版為準，英文版為參考譯文）。所使用第三方軟體的授權聲明，可在應用程式的**偏好設定 ＞ 一般 ＞ 授權**中查看。

## 💬 問題回報與諮詢

請透過本 GitHub 儲存庫的 [Issues](https://github.com/yunatype/yunatype/issues) 提出。回報問題時，請寫明 Yunatype 版本、作業系統（Windows / macOS）版本以及重現步驟。

---

> 本譯文借助 AI 完成。內容以[日文版](../README.md)為準。

Adobe、Photoshop、Illustrator 是 Adobe Inc. 的商標或註冊商標，Figma 是 Figma, Inc. 的商標或註冊商標，Windows 是 Microsoft Corporation 的商標或註冊商標，macOS 是 Apple Inc. 的商標或註冊商標。Affinity 等其他產品名稱是各公司的商標或註冊商標。Yunatype 與這些公司沒有合作關係，也未獲得其認可。

Copyright (c) 2026 yunatype. All rights reserved.
