<div align="center">

<img src="../images/icon.png" alt="Yunatype icon" width="96">

# Yunatype

### Pick fonts faster.

A free font manager for Windows and Mac

[日本語](../README.md) | **English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Latest release](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Free](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Download (latest)](https://github.com/yunatype/yunatype/releases/latest)** · [All versions and release notes](https://github.com/yunatype/yunatype/releases)

If you like Yunatype, please support it with a ⭐ **Star** (top right). It really keeps development going.<br>
It would also be great if you followed [@hello_yuna_dev](https://x.com/hello_yuna_dev) on X.

<sub>Windows 10 / 11 (64-bit) · macOS 11 (Big Sur) or later (Apple Silicon and Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Yunatype's main window: places and collections on the left, fonts shown with sample text on the right">

</div>

Activate the fonts you want, only when you use them (dynamic activation). Manage tens of thousands of fonts without installing them in your OS.

Your system stays light, and the font menus in Photoshop and Illustrator stay tidy. Search, compare, and drop a font straight onto the canvas of your design app. Less stress choosing fonts, and lighter trial and error in your design work.

> [!NOTE]
> Yunatype is free to use (the source code is not public). This repository is for distributing the app and for bug reports and contact. Once installed, the app updates itself to new versions automatically (0.8.4 and later).

---

## 🚀 Install

1. Download the installer from [Releases](https://github.com/yunatype/yunatype/releases/latest) and install it.
   - Windows: `Yunatype_<version>_x64-setup.exe`
   - macOS: `Yunatype_<version>_universal.dmg`
   - The `.sig`, `.tar.gz` and `latest.json` files on the same page are used by the app's automatic updates. You don't need to download them.
2. Start Yunatype and bring in your fonts.
   - **Whole folders**: click **+** next to "**Places**" in the left menu and choose the folder that holds your fonts (local, NAS, external drive).
   - **Single files**: drag and drop font files or zip files onto the Yunatype window. They go into the **Inbox**.
3. Find a font and press **Enter** to activate it. You can also drag and drop a font from the list onto a document in your design app.

If you see a warning while installing, see [Installation details](#-installation-details).

---

## ✨ Features

- **No font installation in your OS**: Fonts are active only while you use them and are deactivated when you quit Yunatype. Nothing is copied into the system font folder.
- **Preview tens of thousands of fonts quickly**: Load folders on local, NAS and external drives, and search by name, foundry, tag and more.
- **Design app integration**: Fonts used in Photoshop, Illustrator, Figma and Affinity documents are activated automatically. You can also drop a font onto a document to place text.
- **Google Fonts** (optional, off by default): Listed together with your own fonts; only the families you activate are downloaded.
- **Languages and themes**: The interface is available in 14 languages, with 5 themes to choose from.
- **Automatic updates**: New versions download in the background and are installed when no fonts are in use or when you quit Yunatype.

---

## 💡 Recommended way to use it

I (YUNA, the developer) use it like this.

- **Don’t install fonts on the OS; build a font library on a NAS**: Keep all your fonts in a folder on your NAS and add that folder under “Folders” in Yunatype.
- **Refer to them only when you need them**: Activate the fonts you need, only while you use them. Yunatype is built to stay fast even when the fonts are on a NAS.
- **Works the same when you’re out**: If you reach your NAS through a VPN such as Tailscale, you can use it just as normal away from your desk.

---

## 🧭 The window

| Area | What it does |
|---|---|
| Left menu | Narrow down by All Fonts, Active Fonts, Favorites, Collections, **Places** (Inbox, your folders, Google Fonts) and more. Click the "Places" and "Collections" headings to collapse them |
| Top row | "**Sample text ▾**": choose or edit the sample text shown in the list |
| Second row | **Search field**, language filter, **View** (☰ list / ▦ grid), **Size** (text size), ⚙ Preferences |
| List | Shows each font with its name and sample text. Click to select, Space to show a large preview |

---

## 📖 How to use it

### Find
- Type a font name, PostScript name, foundry and so on in the search field; the list narrows as you type. Press **Enter** to turn what you typed into a search filter (chip).
- As you type, suggestions for foundries, designers and styles appear above the list. Press **↓** to move to them, **← →** to choose one, and **Enter** to add it as a filter.
- **Esc** goes back one step each time you press it (suggestion → selection → typed text → filters → language filter).
- **Language filter**: Japanese, Simplified and Traditional Chinese, Korean, English, Latin-only fonts, Cyrillic and more (you can choose several).

### Look
- **Space**: Opens QuickLook and shows a large preview, all weights of the family, the character set and details. ↑↓ switches to the previous / next font, ←→ switches weights.
- **Compare**: Select several fonts and press Space to compare them side by side (up to 4).
- Choose the sample text from "Sample text ▾" or type it in the field. Use the **Size** button for text size and the **View** button for columns.

### Use
- **Enter**: Activates the font (press again to deactivate). Ctrl+Enter (⌘+Enter on Mac) activates the whole family.
- Drag and drop a font from the list onto a document in your design app to place the sample text in that font (see [Design app integration](#-design-app-integration)).
- Fonts used in your design app documents are activated automatically when you open the document and deactivated when you close it.

### Organize
- **Inbox**: Drag and drop fonts onto the Yunatype window and they go into the **Inbox**. Font files (`.ttf`, `.otf`, `.ttc`, `.otc`) and **zip files** containing them both work. Zip files are extracted automatically, and the fonts are saved in the Inbox together with their license and other documentation files. When you move fonts to a place, the documentation files move with them into the same folder. Move the fonts you like with **Move to** in the right-click menu, or by dragging them onto a folder under "Places" in the left menu. **Delete** sends fonts you don't need to the trash. Inside the Inbox, you can also delete with the Delete key (⌘+delete on Mac).

  <img src="../images/import.gif" width="800" alt="Dragging a font file from File Explorer onto the Yunatype window adds it to the Inbox, ready to drop onto Photoshop">

- **Favorites** (F), **tags** (T), **collections** (create one with + in the left menu and drag fonts into it).

### Handy keys

| Key | Action |
|---|---|
| `/`, Ctrl+F | Go to the search field |
| ↑↓ (W S) | Move the selection up / down. ↑ on the first row returns to the search field |
| Space | QuickLook |
| Enter | Activate / deactivate |
| Ctrl+A | Select all |
| Ctrl+↑↓ | Change the text size |
| Ctrl+←→ | Change the columns (list ⇄ grid) |
| E | Go to the sample text field |
| Ctrl+W | Close the window |
| ? | Show the list of shortcuts |

On a Mac, read Ctrl as ⌘.

> [!TIP]
> Closing the window does not quit Yunatype. It stays running in the system tray on Windows and in the menu bar on a Mac, and the design app integration keeps working. Click the icon to open the window again. To quit completely, right-click the icon (two-finger click on a Mac) and choose "**Quit Yunatype**".

---

## 🎨 Design app integration

| App | First-time setup | Activates fonts when a document opens | Place text by dropping |
|---|---|---|---|
| Photoshop (Windows) | None (the installer installs the extension) | ✓ | ✓ |
| Photoshop (macOS) | Allow Automation (once) | ✓ | ✓ |
| Illustrator (Windows) | None (the installer installs the extension) | ✓ | ✓ |
| Illustrator (macOS) | Install the extension (once) | ✓ | ✓ |
| Figma Desktop | Register the plugin (once) | ✓ (the plugin must be open) | ✓ (the plugin must be open) |
| Affinity (3.2 or later) | Enable the MCP server (once) | ✓ | ✓ |

### Drop onto your design app to place text

<img src="../images/drop.gif" width="800" alt="Dragging a font from Yunatype's list onto a Photoshop document places the sample text in that font at the drop point">

Drag and drop the fonts selected in the list onto a document in one of the apps in the table above. The sample text shown in the list is placed at the drop point, in that font. Fonts that are not active yet are activated automatically. The mouse pointer shows a busy cursor until the font is applied. Undo (Ctrl+Z / ⌘+Z) removes the placed text.

### Photoshop / Illustrator
When you open a document, Yunatype detects the fonts it uses and activates them automatically (when you close the document, only those fonts are deactivated).

- Photoshop and Illustrator on Windows: the installer installs the extension automatically.
- Photoshop on macOS: no extension needed. The first time, allow Yunatype to control Adobe Photoshop in **System Settings > Privacy & Security > Automation**.
- Illustrator on macOS: once, click "Reinstall / Update Extension" in Yunatype's **Preferences > Integrations** to install the extension.
- The extension runs in the background without opening the panel. To check the connection, open **Window > Extensions > Yunatype** in the app.

### Figma
Use the Figma Desktop plugin "Yunatype". **Only once**, set it up as follows.

1. In Yunatype, open **Preferences > Integrations** and click **"Open plugin folder"** under "Figma Desktop Plugin Integration" (the folder opens with `manifest.json` selected).
2. In Figma Desktop, choose **Plugins > Development > Import plugin from manifest...** and select the `manifest.json` in the folder you opened in step 1 (you can also paste the path copied with "Copy manifest.json path" into the file dialog).
3. Click "Copy" next to **"External API Token"** in Preferences, paste it into the token field in the Figma plugin, and save.

How to use:
- After opening a document, run the plugin (**Plugins > Development > Yunatype**; from the second time, Ctrl+Alt+P / ⌘+Option+P). The plugin has no buttons; it works as soon as you run it. Of the fonts used in the document, the ones in Yunatype are activated automatically. They are deactivated when you close the plugin.
- While the plugin is open, you can drop the selected fonts onto the document to place text.

### Affinity
Affinity (3.2 or later) needs no plugin.

1. Enable the **MCP server** in Affinity's settings.
2. Restart Affinity.

The fonts in the documents you open in Affinity are now activated automatically (and deactivated when you close them). You can check the status in Yunatype's **Preferences > Integrations**.

---

## 📥 Installation details

| OS | File to download | Notes |
|---|---|---|
| Windows 10 / 11 (64-bit) | `Yunatype_<version>_x64-setup.exe` | The installer also installs the Photoshop and Illustrator extensions |
| macOS 11 or later | `Yunatype_<version>_universal.dmg` | Runs on both Apple Silicon and Intel |

Both are on [Releases](https://github.com/yunatype/yunatype/releases/latest). You don't need to download the `.sig`, `.tar.gz` or `latest.json` files. The changes in each version are listed on the same [Releases](https://github.com/yunatype/yunatype/releases) page.

Once installed, the app updates itself to new versions automatically. If you use 0.8.3 or earlier, install the new version manually once.

### Windows
1. Download `Yunatype_<version>_x64-setup.exe` from the table above.
2. Run the downloaded file. Choose a language, read the license agreement, and accept it to start the installation.

### macOS
1. Download `Yunatype_<version>_universal.dmg` from the table above.
2. Open the downloaded dmg, and in the window that appears, drag `Yunatype` to `Applications`.

### "Windows protected your PC"
Yunatype is not code-signed (signing requires a paid certificate), so Windows SmartScreen may show a warning the first time you run it.

1. Click **"More info"** in the warning.
2. Click **"Run anyway"**.

If your browser says the file "isn't commonly downloaded", choose "Keep" to continue.

### macOS says the app "can't be opened"
Yunatype is not notarized by Apple, so macOS may show a warning the first time you open it. The wording depends on the macOS version, for example "cannot be opened because the developer cannot be verified" or "Apple could not verify … is free of malware".

1. Click **"Done"** (or "OK") to close the warning.
2. Open **System Settings > Privacy & Security** and click **"Open Anyway"** next to Yunatype near the bottom of the screen.
3. Click **"Open"** in the confirmation that follows.

On macOS 12 or earlier, the same button is in **System Preferences > Security & Privacy > General**.

### Uninstall
- Windows: remove Yunatype in **Settings > Apps**.
- macOS: move Yunatype in `Applications` to the Trash.

In both cases, fonts in the folders you added to **Places** are not deleted.

> [!WARNING]
> At the end of uninstalling on Windows, you are asked whether to perform a complete uninstall. If you choose **Yes**, the fonts in the Inbox and the fonts you downloaded from Google Fonts are deleted too. To keep them, first use **Move to** to move them into one of your Places folders.

---

## 🛟 Troubleshooting

- **An activated font does not appear in Photoshop or another app**: Use **"Diagnose"** at the bottom of the **"Details"** tab in QuickLook (Space). It checks whether Windows recognizes the font, whether there are duplicate fonts with the same name, and so on. If Windows recognizes it but the app still does not show it, restarting Photoshop may help.
- **The list is empty after importing fonts**: The list appears automatically when the import finishes. If it does not, quit Yunatype and start it again (right-click the icon in the system tray on Windows, or in the menu bar on a Mac, to quit).
- **Updates**: New versions download in the background and are installed when no fonts are in use or when you quit Yunatype. To update right away, click "Restart and update now" in the notification.
- **Fonts on a NAS cannot be read**: Check the network connection and that the folder is accessible.
- **A yellow warning in Figma does not go away**: Press Ctrl+R (reload) once in the Figma file tab.
- **The Figma plugin says "App not running"**: Start Yunatype (the status switches to connected in about 2 seconds).
- **Only one of two fonts with the same name works on Windows**: Windows recognizes only one font with the same family name, weight and italic setting. Yunatype tells you when you drop such a font onto a design app. Activate only the one you want to use.

---

## 🔒 Privacy

Yunatype does not collect or send your name, email address, the names of your fonts or the locations of your files. Settings and data are stored only on your computer (`%LOCALAPPDATA%\Yunatype` on Windows, `~/Library/Application Support/Yunatype` on macOS). Communication with the Adobe extension, the Figma plugin and Affinity stays on your computer.

Yunatype connects to the internet only in the following cases.

- **Usage statistics** (to learn which features are used): Once a day, Yunatype sends only the following: how often each feature is used (search, QuickLook, comparison), the number of errors and crashes, the number of fonts and whether you have Japanese / Simplified Chinese fonts (in rough ranges), the Yunatype version, OS, display language, country (from the OS region setting), a random ID assigned to each device, the date of first use, and how often families in the public Google Fonts list are used. It does not send the names of your fonts, file locations or anything that can identify you. Your IP address reaches the server during the connection (the server does not store it).
  - In regions that require prior consent, such as the EU, the UK, Switzerland, Korea and Brazil (and when the region is unknown), **nothing is sent until you agree**. In other regions, sending starts the day after the notice card is shown.
  - You can turn it off at any time in **Preferences > Privacy**. You can also review what is sent, reset the device ID and delete the data on the server there.
- **When Google Fonts is on** (off by default): Yunatype connects to Google (`fonts.google.com`), GitHub (`google/fonts`), `fonts.googleapis.com` and `raw.githubusercontent.com` to fetch the font list and to preview and download fonts. The interval and number of simultaneous connections are limited to keep requests low. Your font information is not sent (the characters used for previews are). When it is off, Yunatype does not connect.
- **Update check**: At startup, Yunatype asks GitHub for the latest version (your IP address reaches GitHub). You can turn this off with "Check for updates at startup" under **Preferences > General > Software Updates**.

---

## 📄 License

- **Free** to use, for individuals and companies alike, including commercial use and client work (installation on company computers is allowed).
- For details, see [LICENSE](../LICENSE) (the license agreement; the Japanese text is authoritative and the English text is a reference translation). The licenses of the third-party software used in Yunatype can be found in **Preferences > General > License** in the app.

## 💬 Bug reports and contact

Please use [Issues](https://github.com/yunatype/yunatype/issues) on this GitHub repository. For bug reports, include your Yunatype version, OS (Windows / macOS) version and the steps to reproduce.

---

Adobe, Photoshop and Illustrator are trademarks or registered trademarks of Adobe Inc.; Figma of Figma, Inc.; Windows of Microsoft Corporation; and macOS of Apple Inc. Affinity and other product names are trademarks or registered trademarks of their respective owners. Yunatype is not affiliated with or endorsed by these companies.

Copyright (c) 2026 yunatype. All rights reserved.
