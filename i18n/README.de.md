<div align="center">

<img src="../images/icon.png" alt="Yunatype-Symbol" width="96">

# Yunatype

### Schriften schneller auswählen.

Kostenloser Schriftenmanager für Windows und Mac

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | **Deutsch** | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Neueste Version](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Kostenlos](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Download (neueste Version)](https://github.com/yunatype/yunatype/releases/latest)** · [Alle Versionen und Änderungen](https://github.com/yunatype/yunatype/releases)

Wenn dir Yunatype gefällt, unterstütze das Projekt gern mit einem ⭐ **Star** (oben rechts). Das motiviert sehr.<br>
Ich freue mich auch, wenn du [@hello_yuna_dev](https://x.com/hello_yuna_dev) auf X folgst.

<sub>Windows 10 / 11 (64 Bit) · macOS 11 (Big Sur) oder neuer (Apple Silicon und Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Das Hauptfenster von Yunatype: links Orte und Sammlungen, rechts die Schriften mit Beispieltext">

</div>

Aktiviere die Schriften, die du brauchst, nur dann, wenn du sie brauchst (dynamische Aktivierung). Verwalte Zehntausende Schriften, ohne sie im Betriebssystem zu installieren.

Dein System bleibt schlank, und die Schriftmenüs in Photoshop und Illustrator bleiben übersichtlich. Suchen, vergleichen und direkt auf die Arbeitsfläche deiner Designsoftware ziehen. Weniger Stress bei der Schriftwahl und leichteres Ausprobieren beim Gestalten.

> [!NOTE]
> Yunatype ist kostenlos (der Quellcode ist nicht öffentlich). Dieses Repository dient zur Verteilung der App sowie für Fehlermeldungen und Anfragen. Einmal installiert, aktualisiert sich die App automatisch auf neue Versionen (ab 0.8.4).

---

## 🚀 Installation

1. Lade das Installationsprogramm von [Releases](https://github.com/yunatype/yunatype/releases/latest) herunter und installiere es.
   - Windows: `Yunatype_<Version>_x64-setup.exe`
   - macOS: `Yunatype_<Version>_universal.dmg`
   - Die Dateien `.sig`, `.tar.gz` und `latest.json` auf derselben Seite werden für die automatischen Updates der App verwendet. Du musst sie nicht herunterladen.
2. Starte Yunatype und füge deine Schriften hinzu.
   - **Ganze Ordner**: Klicke im linken Menü neben „**Orte**“ auf **＋** und wähle den Ordner mit deinen Schriften (lokal, NAS, externes Laufwerk).
   - **Einzelne Dateien**: Ziehe Schriftdateien oder ZIP-Dateien in das Yunatype-Fenster. Sie landen in der **Inbox**.
3. Such dir eine Schrift aus und aktiviere sie mit **Enter**. Du kannst Schriften aus der Liste auch per Drag & Drop in ein Dokument deiner Designsoftware ziehen.

Wenn bei der Installation eine Warnung erscheint, sieh dir die [Installationsdetails](#-installationsdetails) an.

---

## ✨ Funktionen

- **Keine Schriftinstallation im Betriebssystem**: Schriften sind nur aktiv, solange du sie verwendest, und werden beim Beenden von Yunatype deaktiviert. Nichts wird in den Schriftenordner des Systems kopiert.
- **Zehntausende Schriften schnell in der Vorschau**: Lade Ordner von lokalen Laufwerken, NAS und externen Laufwerken und suche nach Name, Hersteller, Tag und mehr.
- **Anbindung an Designsoftware**: Schriften, die in Photoshop-, Illustrator-, Figma- und Affinity-Dokumenten verwendet werden, werden automatisch aktiviert. Du kannst auch eine Schrift in ein Dokument ziehen, um Text zu platzieren.
- **Google Fonts** (optional, standardmäßig aus): Erscheinen in derselben Liste wie deine eigenen Schriften; nur die Familien, die du aktivierst, werden heruntergeladen.
- **Sprachen und Designs**: Die Oberfläche gibt es in 14 Sprachen, dazu 5 Designs zur Auswahl.
- **Automatische Updates**: Neue Versionen werden im Hintergrund heruntergeladen und installiert, wenn keine Schriften verwendet werden oder wenn du Yunatype beendest.

---

## 💡 Empfohlene Arbeitsweise

Ich (YUNA, der Entwickler) arbeite selbst so.

- **Schriften nicht im Betriebssystem installieren, sondern eine Schriftbibliothek auf einem NAS anlegen**: Lege alle Schriften in einem Ordner auf deinem NAS ab und füge diesen Ordner in Yunatype unter „Ordner“ hinzu.
- **Nur bei Bedarf darauf zugreifen**: Aktiviere die Schriften, die du brauchst, nur für die Dauer der Nutzung. Yunatype ist so gebaut, dass es auch mit Schriften auf einem NAS schnell bleibt.
- **Auch unterwegs wie gewohnt**: Wenn du dein NAS über ein VPN wie Tailscale erreichst, kannst du Yunatype auch unterwegs ganz normal nutzen.

---

## 🧭 Das Fenster

| Bereich | Funktion |
|---|---|
| Linkes Menü | Filtern nach Alle Schriften, Aktive Schriften, Favoriten, Sammlungen, **Orte** (Inbox, deine Ordner, Google Fonts) und mehr. Mit einem Klick auf die Überschriften „Orte“ und „Sammlungen“ lassen sie sich einklappen |
| Obere Zeile | „**Beispieltext ▾**“: den in der Liste angezeigten Beispieltext auswählen oder bearbeiten |
| Zweite Zeile | **Suchfeld**, Sprachfilter, **Ansicht** (☰ Liste / ▦ Raster), **Size** (Textgröße), ⚙ Einstellungen |
| Liste | Zeigt jede Schrift mit Namen und Beispieltext. Klicken zum Auswählen, Leertaste für eine große Vorschau |

---

## 📖 Bedienung

### Suchen
- Gib einen Schriftnamen, PostScript-Namen, Hersteller usw. in das Suchfeld ein; die Liste wird sofort gefiltert. Mit **Enter** wird die Eingabe als Suchfilter (Chip) übernommen.
- Während der Eingabe erscheinen über der Liste Vorschläge für Hersteller, Designer und Stile. Mit **↓** wechselst du zu den Vorschlägen, mit **← →** wählst du einen aus und mit **Enter** fügst du ihn als Filter hinzu.
- **Esc** geht bei jedem Drücken einen Schritt zurück (Vorschlag → Auswahl → eingegebener Text → Filter → Sprachfilter).
- **Sprachfilter**: Filtern nach Japanisch, vereinfachtem und traditionellem Chinesisch, Koreanisch, Englisch, rein lateinischen Schriften, Kyrillisch und mehr (Mehrfachauswahl möglich).

### Ansehen
- **Leertaste**: Öffnet die Übersicht mit großer Vorschau, allen Schnitten der Familie, dem Zeichensatz und Details. ↑↓ wechselt zur vorherigen/nächsten Schrift, ←→ wechselt den Schnitt.
- **Vergleichen**: Wähle mehrere Schriften aus und drücke die Leertaste, um sie nebeneinander zu vergleichen (bis zu 4).
- Den Beispieltext wählst du unter „Beispieltext ▾“ oder gibst ihn im Feld ein. Die Textgröße stellst du mit der Schaltfläche **Size** ein, die Spaltenanzahl mit **Ansicht**.

### Verwenden
- **Enter**: Aktiviert die Schrift (erneut drücken zum Deaktivieren). Strg+Enter (⌘+Enter auf dem Mac) aktiviert die ganze Familie.
- Ziehe eine Schrift aus der Liste in ein Dokument deiner Designsoftware, um den Beispieltext in dieser Schrift zu platzieren (siehe [Anbindung an Designsoftware](#-anbindung-an-designsoftware)).
- Schriften, die in Dokumenten deiner Designsoftware verwendet werden, werden beim Öffnen des Dokuments automatisch aktiviert und beim Schließen automatisch deaktiviert.

### Ordnen
- **Inbox**: Ziehe Schriften in das Yunatype-Fenster, und sie landen in der **Inbox**. Schriftdateien (`.ttf`, `.otf`, `.ttc`, `.otc`) und **ZIP-Dateien** mit Schriften funktionieren beide. ZIP-Dateien werden automatisch entpackt, und die Schriften werden zusammen mit Lizenz- und anderen Begleitdateien in der Inbox gespeichert. Wenn du Schriften an einen Ort verschiebst, wandern die Begleitdateien mit in denselben Ordner. Schriften, die dir gefallen, verschiebst du mit „**Verschieben nach**“ im Kontextmenü oder indem du sie auf einen Ordner unter „Orte“ im linken Menü ziehst. Schriften, die du nicht brauchst, schickst du mit „**Löschen**“ in den Papierkorb. In der Inbox kannst du auch mit der Entf-Taste löschen (⌘+delete auf dem Mac).

  <img src="../images/import.gif" width="800" alt="Eine Schriftdatei aus dem Explorer in das Yunatype-Fenster ziehen: Sie landet in der Inbox und kann direkt in Photoshop verwendet werden">

- **Favoriten** (F), **Tags** (T), **Sammlungen** (mit ＋ im linken Menü anlegen und Schriften hineinziehen).

### Praktische Tastenkürzel

| Taste | Aktion |
|---|---|
| `/`, Strg+F | Zum Suchfeld |
| ↑↓ (W S) | Auswahl nach oben/unten bewegen. ↑ in der ersten Zeile führt zurück zum Suchfeld |
| Leertaste | Übersicht |
| Enter | Aktivieren / Deaktivieren |
| Strg+A | Alles auswählen |
| Strg+↑↓ | Textgröße ändern |
| Strg+←→ | Spaltenanzahl ändern (Liste ⇄ Raster) |
| E | Zum Beispieltextfeld |
| Strg+W | Fenster schließen |
| ? | Liste der Tastenkürzel anzeigen |

Auf dem Mac entspricht Strg der Taste ⌘.

> [!TIP]
> Das Schließen des Fensters beendet Yunatype nicht. Es läuft unter Windows im Infobereich der Taskleiste und auf dem Mac in der Menüleiste weiter, und die Anbindung an deine Designsoftware bleibt aktiv. Klicke auf das Symbol, um das Fenster wieder zu öffnen. Zum vollständigen Beenden klickst du mit der rechten Maustaste auf das Symbol (auf dem Mac mit zwei Fingern) und wählst „**Yunatype beenden**“.

---

## 🎨 Anbindung an Designsoftware

| App | Ersteinrichtung | Aktiviert Schriften beim Öffnen eines Dokuments | Text per Drag & Drop platzieren |
|---|---|---|---|
| Photoshop (Windows) | Keine (das Installationsprogramm installiert die Erweiterung) | ✓ | ✓ |
| Photoshop (macOS) | Automation erlauben (einmalig) | ✓ | ✓ |
| Illustrator (Windows) | Keine (das Installationsprogramm installiert die Erweiterung) | ✓ | ✓ |
| Illustrator (macOS) | Erweiterung installieren (einmalig) | ✓ | ✓ |
| Figma Desktop | Plug-in registrieren (einmalig) | ✓ (Plug-in muss geöffnet sein) | ✓ (Plug-in muss geöffnet sein) |
| Affinity (ab 3.2) | MCP-Server aktivieren (einmalig) | ✓ | ✓ |

### In die Designsoftware ziehen, um Text zu platzieren

<img src="../images/drop.gif" width="800" alt="Zieht man eine Schrift aus der Yunatype-Liste in ein Photoshop-Dokument, wird der Beispieltext in dieser Schrift an der Ablagestelle platziert">

Ziehe die in der Liste ausgewählten Schriften in ein Dokument einer der Apps aus der Tabelle oben. Der in der Liste angezeigte Beispieltext wird an der Ablagestelle in dieser Schrift platziert. Noch nicht aktive Schriften werden automatisch aktiviert. Bis die Schrift angewendet ist, zeigt der Mauszeiger einen Wartecursor. Mit Rückgängig (Strg+Z / ⌘+Z) entfernst du den platzierten Text.

### Photoshop / Illustrator
Beim Öffnen eines Dokuments erkennt Yunatype die verwendeten Schriften und aktiviert sie automatisch (beim Schließen des Dokuments werden nur diese Schriften wieder deaktiviert).

- Photoshop und Illustrator unter Windows: Das Installationsprogramm installiert die Erweiterung automatisch.
- Photoshop unter macOS: Keine Erweiterung nötig. Erlaube Yunatype beim ersten Mal unter **Systemeinstellungen ＞ Datenschutz & Sicherheit ＞ Automation**, Adobe Photoshop zu steuern.
- Illustrator unter macOS: Klicke einmalig in den **Einstellungen ＞ Integrationen** von Yunatype auf „Erweiterung neu installieren / aktualisieren“, um die Erweiterung zu installieren.
- Die Erweiterung läuft im Hintergrund, ohne dass das Bedienfeld geöffnet sein muss. Um die Verbindung zu prüfen, öffne in der App **Fenster ＞ Erweiterungen ＞ Yunatype**.

### Figma
Verwende das Figma-Desktop-Plug-in „Yunatype“. **Nur einmalig** richtest du es wie folgt ein.

1. Öffne in Yunatype **Einstellungen ＞ Integrationen** und klicke im Bereich „Anbindung an das Figma-Desktop-Plug-in“ auf **„Plug-in-Ordner öffnen“** (der Ordner öffnet sich mit ausgewählter `manifest.json`).
2. Wähle in Figma Desktop **Plugins ＞ Development ＞ Import plugin from manifest...** und dann die `manifest.json` aus dem in Schritt 1 geöffneten Ordner (du kannst auch den mit „Pfad der manifest.json kopieren“ kopierten Pfad in den Dateidialog einfügen).
3. Klicke in den Einstellungen neben **„Externes API-Token“** auf „Kopieren“, füge es in das Token-Feld des Figma-Plug-ins ein und speichere.

Verwendung:
- Starte nach dem Öffnen eines Dokuments das Plug-in (**Plugins ＞ Development ＞ Yunatype**; ab dem zweiten Mal mit Strg+Alt+P / ⌘+Option+P). Das Plug-in hat keine Schaltflächen; es arbeitet, sobald du es startest. Von den im Dokument verwendeten Schriften werden diejenigen, die in Yunatype vorhanden sind, automatisch aktiviert. Beim Schließen des Plug-ins werden sie deaktiviert.
- Solange das Plug-in geöffnet ist, kannst du ausgewählte Schriften in das Dokument ziehen, um Text zu platzieren.

### Affinity
Affinity (ab 3.2) benötigt kein Plug-in.

1. Aktiviere in den Einstellungen von Affinity den **MCP-Server**.
2. Starte Affinity neu.

Ab jetzt werden die Schriften der in Affinity geöffneten Dokumente automatisch aktiviert (und beim Schließen deaktiviert). Den Status kannst du in Yunatype unter **Einstellungen ＞ Integrationen** prüfen.

---

## 📥 Installationsdetails

| Betriebssystem | Herunterzuladende Datei | Hinweise |
|---|---|---|
| Windows 10 / 11 (64 Bit) | `Yunatype_<Version>_x64-setup.exe` | Das Installationsprogramm installiert auch die Erweiterungen für Photoshop und Illustrator |
| macOS 11 oder neuer | `Yunatype_<Version>_universal.dmg` | Läuft auf Apple Silicon und Intel |

Beide findest du unter [Releases](https://github.com/yunatype/yunatype/releases/latest). Die Dateien `.sig`, `.tar.gz` und `latest.json` musst du nicht herunterladen. Die Änderungen jeder Version stehen ebenfalls auf der Seite [Releases](https://github.com/yunatype/yunatype/releases).

Einmal installiert, aktualisiert sich die App automatisch auf neue Versionen. Wenn du 0.8.3 oder älter verwendest, installiere die neue Version einmalig manuell.

### Windows
1. Lade `Yunatype_<Version>_x64-setup.exe` aus der Tabelle oben herunter.
2. Führe die heruntergeladene Datei aus. Wähle eine Sprache, lies den Lizenzvertrag und stimme zu, um die Installation zu starten.

### macOS
1. Lade `Yunatype_<Version>_universal.dmg` aus der Tabelle oben herunter.
2. Öffne die heruntergeladene DMG-Datei und ziehe im angezeigten Fenster `Yunatype` auf `Applications`.

### „Der Computer wurde durch Windows geschützt“
Yunatype ist nicht codesigniert (dafür ist ein kostenpflichtiges Zertifikat nötig), daher kann Windows SmartScreen beim ersten Start eine Warnung anzeigen.

1. Klicke in der Warnung auf **„Weitere Informationen“**.
2. Klicke auf **„Trotzdem ausführen“**.

Wenn dein Browser meldet, dass die Datei „nicht häufig heruntergeladen“ wird, wähle „Beibehalten“, um fortzufahren.

### macOS meldet, dass die App „nicht geöffnet werden kann“
Yunatype ist nicht von Apple notarisiert, daher kann macOS beim ersten Öffnen eine Warnung anzeigen. Der Wortlaut hängt von der macOS-Version ab, zum Beispiel „kann nicht geöffnet werden, da der Entwickler nicht verifiziert werden kann“ oder „Apple konnte nicht überprüfen, ob … frei von Schadsoftware ist“.

1. Klicke in der Warnung auf **„Fertig“** (oder „OK“), um sie zu schließen.
2. Öffne **Systemeinstellungen ＞ Datenschutz & Sicherheit** und klicke unten im Fenster neben Yunatype auf **„Dennoch öffnen“**.
3. Klicke in der folgenden Bestätigung auf **„Öffnen“**.

Unter macOS 12 oder älter findest du dieselbe Schaltfläche unter **Systemeinstellungen ＞ Sicherheit ＞ Allgemein**.

### Deinstallation
- Windows: Entferne Yunatype unter **Einstellungen ＞ Apps**.
- macOS: Bewege Yunatype aus `Applications` in den Papierkorb.

In beiden Fällen werden die Schriften in den Ordnern, die du unter **Orte** hinzugefügt hast, nicht gelöscht.

> [!WARNING]
> Am Ende der Deinstallation unter Windows wirst du gefragt, ob Yunatype vollständig deinstalliert werden soll. Wenn du **Ja** wählst, werden auch die Schriften im Inbox und die von Google Fonts heruntergeladenen Schriften gelöscht. Um sie zu behalten, verschiebe sie vorher mit **Verschieben nach** in einen deiner Orte-Ordner.

---

## 🛟 Fehlerbehebung

- **Eine aktivierte Schrift erscheint nicht in Photoshop oder einer anderen App**: Nutze **„Diagnose“ ganz unten im Tab „Details“** der Übersicht (Leertaste). Sie prüft, ob Windows die Schrift erkennt, ob es doppelte Schriften mit gleichem Namen gibt usw. Wenn Windows die Schrift erkennt, die App sie aber trotzdem nicht anzeigt, hilft oft ein Neustart von Photoshop.
- **Die Liste ist nach dem Hinzufügen von Schriften leer**: Die Liste erscheint automatisch, sobald der Import abgeschlossen ist. Falls nicht, beende Yunatype und starte es neu (zum Beenden mit der rechten Maustaste auf das Symbol im Infobereich unter Windows bzw. in der Menüleiste auf dem Mac klicken).
- **Updates**: Neue Versionen werden im Hintergrund heruntergeladen und installiert, wenn keine Schriften verwendet werden oder wenn du Yunatype beendest. Um sofort zu aktualisieren, klicke in der Benachrichtigung auf „Jetzt neu starten und aktualisieren“.
- **Schriften auf einem NAS können nicht gelesen werden**: Prüfe die Netzwerkverbindung und ob der Ordner erreichbar ist.
- **Eine gelbe Warnung in Figma verschwindet nicht**: Drücke im Figma-Dateitab einmal Strg+R (neu laden).
- **Das Figma-Plug-in zeigt „App nicht gestartet“**: Starte Yunatype (nach etwa 2 Sekunden wechselt die Anzeige auf verbunden).
- **Unter Windows funktioniert nur eine von zwei gleichnamigen Schriften**: Windows erkennt nur eine Schrift mit gleichem Familiennamen, gleichem Schnitt und gleicher Kursiv-Einstellung. Yunatype weist dich darauf hin, wenn du eine solche Schrift in eine Designsoftware ziehst. Aktiviere nur die, die du verwenden möchtest.

---

## 🔒 Datenschutz

Yunatype erfasst und sendet weder deinen Namen noch deine E-Mail-Adresse, die Namen deiner Schriften oder die Speicherorte deiner Dateien. Einstellungen und Daten werden nur auf deinem Computer gespeichert (`%LOCALAPPDATA%\Yunatype` unter Windows, `~/Library/Application Support/Yunatype` unter macOS). Die Kommunikation mit der Adobe-Erweiterung, dem Figma-Plug-in und Affinity bleibt auf deinem Computer.

Yunatype verbindet sich nur in den folgenden Fällen mit dem Internet.

- **Nutzungsstatistik** (um zu erfahren, welche Funktionen genutzt werden): Einmal täglich sendet Yunatype nur Folgendes: wie oft jede Funktion genutzt wird (Suche, Übersicht, Vergleich), die Anzahl von Fehlern und Abstürzen, die Anzahl der Schriften und ob japanische/vereinfacht-chinesische Schriften vorhanden sind (in groben Bereichen), die Yunatype-Version, das Betriebssystem, die Anzeigesprache, das Land (aus der Regionseinstellung des Betriebssystems), eine zufällige ID pro Gerät, das Datum der ersten Nutzung sowie wie oft Familien aus der öffentlichen Google-Fonts-Liste verwendet werden. Die Namen deiner Schriften, Dateispeicherorte oder Informationen, die dich identifizieren könnten, werden nicht gesendet. Während der Verbindung erreicht deine IP-Adresse den Server (der Server speichert sie nicht).
  - In Regionen, die eine vorherige Einwilligung erfordern, etwa in der EU, im Vereinigten Königreich, in der Schweiz, in Korea und in Brasilien (und wenn die Region unbekannt ist), **wird nichts gesendet, bis du zustimmst**. In anderen Regionen beginnt das Senden am Tag nach der Anzeige der Hinweiskarte.
  - Du kannst die Statistik jederzeit unter **Einstellungen ＞ Datenschutz** ausschalten. Dort kannst du auch einsehen, was gesendet wird, die Geräte-ID zurücksetzen und die Daten auf dem Server löschen.
- **Wenn Google Fonts eingeschaltet ist** (standardmäßig aus): Yunatype verbindet sich mit Google (`fonts.google.com`), GitHub (`google/fonts`), `fonts.googleapis.com` und `raw.githubusercontent.com`, um die Schriftenliste abzurufen und Schriften in der Vorschau anzuzeigen und herunterzuladen. Abstand und Anzahl gleichzeitiger Verbindungen sind begrenzt, um die Anfragen gering zu halten. Informationen über deine Schriften werden nicht gesendet (die Zeichen für die Vorschau schon). Wenn die Funktion ausgeschaltet ist, verbindet sich Yunatype nicht.
- **Update-Prüfung**: Beim Start fragt Yunatype bei GitHub die neueste Version ab (dabei erreicht deine IP-Adresse GitHub). Du kannst das unter **Einstellungen ＞ Allgemein ＞ Software-Updates** mit „Beim Start nach Updates suchen“ ausschalten.

---

## 📄 Lizenz

- **Kostenlos** nutzbar, für Privatpersonen wie für Unternehmen, auch für berufliche Gestaltungsarbeiten (die Installation auf Firmencomputern ist erlaubt).
- Details findest du in der [LICENSE](../LICENSE) (Lizenzvertrag; maßgeblich ist der japanische Text, der englische Text ist eine Referenzübersetzung). Die Lizenzen der verwendeten Drittanbietersoftware findest du in der App unter **Einstellungen ＞ Allgemein ＞ Lizenz**.

## 💬 Fehlermeldungen und Kontakt

Bitte nutze die [Issues](https://github.com/yunatype/yunatype/issues) dieses GitHub-Repositorys. Gib bei Fehlermeldungen deine Yunatype-Version, die Version deines Betriebssystems (Windows / macOS) und die Schritte zum Nachvollziehen an.

---

> Diese Übersetzung wurde mit Unterstützung von KI erstellt. Maßgeblich ist die [japanische Fassung](../README.md).

Adobe, Photoshop und Illustrator sind Marken oder eingetragene Marken von Adobe Inc.; Figma von Figma, Inc.; Windows von Microsoft Corporation; und macOS von Apple Inc. Affinity und andere Produktnamen sind Marken oder eingetragene Marken ihrer jeweiligen Inhaber. Yunatype steht in keiner Verbindung zu diesen Unternehmen und wird nicht von ihnen unterstützt.

Copyright (c) 2026 yunatype. All rights reserved.
