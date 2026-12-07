# Yunatype

Activate the fonts you need, only when you need them (dynamic activation). Yunatype is a free font manager for Windows and macOS that lets you manage tens of thousands of fonts without installing them in your OS.

Your system stays light, and the font menus in Photoshop and Illustrator stay tidy. Search, compare, and drop a font straight onto the canvas of your design app. Less stress choosing fonts, and faster trial and error in your design work.

**Supported**: Windows 10 / 11 (64-bit), macOS 11 (Big Sur) or later (Apple Silicon and Intel)

**日本語**: [README.md](README.md)

---

## 🚀 Getting started

1. Download the installer from [Releases](https://github.com/yunatype/yunatype/releases/latest) (`Yunatype_<version>_x64-setup.exe` for Windows, the `.dmg` for macOS) and install it.
2. Start Yunatype and bring in your fonts.
   - **Whole folders**: click **+** next to "**Places**" in the left menu and pick the folder that holds your fonts (local, NAS, external drive).
   - **Single files**: drop fonts or zip files onto the Yunatype window. They go into the **Inbox**.
3. Find a font and press **Enter** to activate it. You can also drag and drop it onto a document in your design app.

If you see a warning while installing, see [Installation details](#-installation-details).

---

## ✨ Features

- **No installation**: Fonts are active only while you need them and are cleaned up when you quit. Nothing is copied into the system font folder.
- **Fast, even with tens of thousands of fonts**: Import folders on local, NAS and external drives, and search by name, foundry, tag and more.
- **Design app integration**: Fonts used in Photoshop, Illustrator, Figma and Affinity documents are activated automatically, and you can drop a card onto a document to place text.
- **Diagnose**: Finds out why an activated font does not show up (at the bottom of the "Details" tab in QuickLook).
- **Google Fonts** (optional, off by default): Listed together with your own fonts; only the families you activate are downloaded.
- **14 interface languages and 5 themes**.

---

## 🧭 The window

| Area | What it does |
|---|---|
| Left menu | Narrow down by All Fonts, Active Fonts, Favorites, Collections, **Places** (Inbox, your folders, Google Fonts) and more. Click the "Places" and "Collections" headings to fold them |
| Top row | "**Sample text ▾**": choose or edit the text shown in the list |
| Second row | **Search field**, language filter, **View** (☰ list / ▦ grid), **Size**, ⚙ Preferences |
| List | Font cards. Click to select, Space for a large preview |

---

## 📖 How to use it

### Find
- Type a font name, PostScript name, foundry and so on; the list narrows as you type. Press **Enter** to turn the word into a filter chip.
- Suggestions for foundries, designers and styles appear above the list. Press **↓** to reach them, **← →** to pick one, **Enter** to add it.
- **Esc** goes back one step each time (suggestion → selection → text → filters → language filter).
- **Language filter**: Japanese, Simplified and Traditional Chinese, Korean, English, Latin-only fonts, Cyrillic and more (several at once).

### Look
- **Space**: QuickLook with a large specimen, all weights, the character set and details. ↑↓ for the previous / next font, ←→ for weights.
- **Compare**: select several fonts and press Space (up to 4).
- Change the sample text from "Sample text ▾" or by typing in its field. Use the **Size** and **View** buttons for text size and columns.

### Use
- **Enter**: activate (press again to deactivate). Ctrl+Enter (⌘+Enter on Mac) for the whole family.
- Drag a card onto a document in your design app to place the sample text in that font (see [Design app integration](#-design-app-integration)).
- Fonts used in your design app documents are activated when you open them and deactivated when you close them.

### Organize
- **Inbox**: fonts dropped onto the window land here. Move the ones you like with **Move to** in the right-click menu, or drag them onto a place in the left menu. **Delete** sends the rest to the trash (Delete key, or ⌘+delete on Mac).
- **Favorites** (F), **tags** (T), **collections** (create one with + in the left menu and drag cards into it).

### Handy keys

| Key | Action |
|---|---|
| `/`, Ctrl+F | Go to the search field |
| ↑↓ (W S) | Move through fonts. ↑ on the first row returns to the search field |
| Space | QuickLook |
| Enter | Activate / deactivate |
| Ctrl+A | Select all |
| Ctrl+↑↓ | Text size |
| Ctrl+←→ | Columns (list ⇄ grid) |
| E | Go to the sample text field |
| Ctrl+W | Close the window |
| ? | List of shortcuts |

On a Mac, read Ctrl as ⌘. Closing the window keeps Yunatype running in the system tray (the menu bar on a Mac).

---

## 🎨 Design app integration

| App | First-time setup | Activates fonts when a document opens | Place text by dropping |
|---|---|---|---|
| Photoshop (Windows) | None (the installer adds the extension) | ✓ | ✓ |
| Photoshop (macOS) | Allow Automation (once) | ✓ | ✓ |
| Illustrator (Windows) | None (the installer adds the extension) | ✓ | ✓ |
| Illustrator (macOS) | Install the extension (once) | ✓ | ✓ |
| Figma Desktop | Register the plugin (once) | ✓ (while the plugin is open) | ✓ (while the plugin is open) |
| Affinity (3.2 or later) | Enable the MCP server (once) | ✓ | ✓ |

### Drop onto your design app to place text
Drag and drop the fonts selected in the list onto a document in one of the apps above. The sample text shown in the list is placed at the drop point, in that font. Fonts that are not active yet are activated automatically. The mouse pointer shows a busy cursor until the font is applied. Undo (Ctrl+Z / ⌘+Z) removes the placed text.

### Photoshop / Illustrator
When you open a document, Yunatype detects the fonts it uses and activates them automatically (when you close the document, only those fonts are deactivated).

- Photoshop and Illustrator on Windows: the installer adds the extension automatically.
- Photoshop on macOS: no extension needed. The first time, allow Yunatype to control Adobe Photoshop in **System Settings > Privacy & Security > Automation**.
- Illustrator on macOS: once, click "Reinstall / Update Extension" in Yunatype's **Preferences > Integrations** to install the extension.
- Apps with the extension work in the background without opening the panel. To check the connection, open **Window > Extensions > Yunatype** in the app.

### Figma
Use the Figma Desktop plugin "Yunatype". **Only once**, set it up as follows.

1. In Yunatype, open **Preferences > Integrations** and click **"Open plugin folder"** under "Figma Desktop Plugin Integration" (the folder opens with `manifest.json` selected).
2. In Figma Desktop, choose **Plugins > Development > Import plugin from manifest...** and select the `manifest.json` from step 1 (you can also paste its path with "Copy manifest.json path").
3. Click "Copy" next to **"External API Token"** in Preferences, paste it into the token field of the Figma plugin, and save.

How to use:
- After opening a document, run the plugin (**Plugins > Development > Yunatype**; from the second time, Ctrl+Alt+P / ⌘+Option+P). There are no buttons. Of the fonts used in the document, the ones Yunatype has are activated automatically. They are deactivated when you close the plugin.
- While the plugin is open, you can drop the selected fonts onto the document to place text.

### Affinity
Affinity (3.2 or later) needs no plugin.

1. Enable the **MCP server** in Affinity's settings.
2. Restart Affinity.

The fonts in the documents you open in Affinity are now activated automatically (and deactivated when you close them). You can check the status in Yunatype's **Preferences > Integrations**.

---

## 📥 Installation details

### Windows
1. Download the latest `Yunatype_<version>_x64-setup.exe` from [Releases](https://github.com/yunatype/yunatype/releases/latest).
2. Run the downloaded file. Choose a language, read the license agreement, and accept it to start the installation.

### macOS
1. Download the latest `.dmg` from [Releases](https://github.com/yunatype/yunatype/releases/latest) (it runs on both Apple Silicon and Intel).
2. In the window that opens, drag `Yunatype` to `Applications`.

### "Windows protected your PC"
Yunatype is not code-signed (signing requires a paid certificate), so Windows SmartScreen may show a warning the first time you run it.

1. Click **"More info"** in the warning.
2. Click **"Run anyway"**.

If your browser says the file "isn't commonly downloaded", choose "Keep" to continue.

### "Developer cannot be verified" (macOS)
Yunatype is not signed or notarized by Apple, so macOS may show a warning the first time you open it.

1. Click **"Done"** (or "OK") to close the warning.
2. Open **System Settings > Privacy & Security** and click **"Open Anyway"** next to Yunatype near the bottom.
3. Click **"Open"** in the confirmation that follows.

### Uninstall
- Windows: remove Yunatype in "Settings > Apps".
- macOS: move Yunatype in `Applications` to the Trash.

In both cases, your font files are not deleted.

---

## 🛟 Troubleshooting

- **An activated font does not show up in Photoshop or another app**: Use **"Diagnose"** at the bottom of the **"Details"** tab in QuickLook (Space). It checks whether Windows recognizes the font, whether there are duplicate fonts with the same name, and so on. If Windows recognizes it but the app still does not show it, restarting Photoshop may help.
- **The list is empty after importing fonts**: The list appears automatically when the import finishes. If it does not, quit Yunatype (you can also quit from the tray icon; on a Mac, right-click the menu bar icon) and start it again.
- **Updates**: New versions download in the background and are installed when fonts are not in use or when you quit Yunatype. To install right away, click "Restart and update now" in the notice.
- **Fonts on a NAS cannot be read**: Check the network connection and that the folder is accessible.
- **A yellow warning in Figma does not go away**: Press Ctrl+R (reload) once in the Figma file tab.
- **The Figma plugin says "App not running"**: Start Yunatype (it switches to connected in about 2 seconds).
- **Only one of two fonts with the same name works on Windows**: Windows shows only one font with the same family name, weight and italic setting. Yunatype tells you when you drop such a font onto a design app. Activate only the one you want to use.

---

## 🔒 Privacy

Yunatype does not collect or send your name, email address, the names of your fonts or the locations of your files. Settings and data are stored only on your computer (`%LOCALAPPDATA%\Yunatype` on Windows, `~/Library/Application Support/Yunatype` on macOS). Communication with the Adobe extension, the Figma plugin and Affinity stays on your computer.

Yunatype connects to the internet only in the following cases.

- **Usage statistics** (to learn which features are used): Once a day, Yunatype sends only the following: how often features are used (search, QuickLook, comparison), the number of errors and crashes, the number of fonts and whether you have Japanese / Simplified Chinese fonts (in rough ranges), the Yunatype version, OS, display language, country (from the OS region setting), a random ID for this device, the date of first use, and how often families in the public Google Fonts catalog are used. It does not send the names of your fonts, file locations or anything that identifies you. Your IP address reaches the server during the connection (the server does not store it).
  - In regions that require consent first, such as the EU, the UK, Switzerland, Korea and Brazil (and when the region is unknown), **nothing is sent until you agree**. In other regions, sending starts the day after the notice card is shown.
  - You can turn it off at any time in **Preferences > Privacy**. You can also review what is sent, reset the device ID and delete the data on the server there.
- **When Google Fonts is on** (off by default): Yunatype connects to Google (`fonts.google.com`), GitHub (`google/fonts`), `fonts.googleapis.com` and `raw.githubusercontent.com` to fetch the catalog and to preview and download fonts. Requests are limited in interval and concurrency. Your font information is not sent (the characters used for previews are). When it is off, Yunatype does not connect.
- **Update check**: At startup, Yunatype asks GitHub for the latest version (your IP address reaches GitHub). You can turn this off with **"Check for updates at startup"** under **Preferences > General > Software Updates**.

---

## 📄 License

- **Free** to use, for individuals and companies, for personal and commercial work alike (including installation on company computers).
- For details, read [LICENSE](LICENSE) (the license agreement; the Japanese text is authoritative and the English text is a reference translation). The licenses of the third-party software used in Yunatype are available in **Preferences > General > License** in the app.

## 💬 Bug reports and contact

Please use [Issues](https://github.com/yunatype/yunatype/issues) on this GitHub repository. For bug reports, include your Yunatype version, OS (Windows / macOS) version and the steps to reproduce.

---

Adobe, Photoshop and Illustrator are trademarks or registered trademarks of Adobe Inc.; Figma of Figma, Inc.; Windows of Microsoft Corporation; and macOS of Apple Inc. Affinity and other product names are trademarks or registered trademarks of their respective owners. Yunatype is not affiliated with or endorsed by these companies.

Copyright (c) 2026 yunatype. All rights reserved.
