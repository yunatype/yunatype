<div align="center">

<img src="../images/icon.png" alt="Yunatype-ikon" width="96">

# Yunatype

### Vælg skrifttyper hurtigere.

En gratis skrifttypeadministrator til Windows og Mac

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | **Dansk**

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Nyeste version](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Gratis](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Download (nyeste version)](https://github.com/yunatype/yunatype/releases/latest)** · [Alle versioner og udgivelsesnoter](https://github.com/yunatype/yunatype/releases)

Kan du lide Yunatype, så støt projektet med en ⭐ **Star** (øverst til højre). Det er en stor motivation for udviklingen.<br>
Vi bliver også glade, hvis du følger [@hello_yuna_dev](https://x.com/hello_yuna_dev) på X.

<sub>Windows 10 / 11 (64-bit) · macOS 11 (Big Sur) eller nyere (Apple Silicon og Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Yunatypes hovedvindue: placeringer og samlinger til venstre, skrifttyper vist med eksempeltekst til højre">

</div>

Aktivér de skrifttyper, du vil bruge, kun når du bruger dem (dynamisk aktivering). Administrer titusindvis af skrifttyper uden at installere dem i systemet.

Systemet forbliver let, og skrifttypemenuerne i Photoshop og Illustrator forbliver overskuelige. Søg, sammenlign, og træk en skrifttype direkte ind på lærredet i dit designprogram. Mindre stress, når du vælger skrifttyper, og lettere afprøvning i dit designarbejde.

> [!NOTE]
> Yunatype er gratis at bruge (kildekoden er ikke offentlig). Dette repository bruges til at distribuere appen og til fejlrapporter og spørgsmål. Når appen først er installeret, opdaterer den sig selv automatisk til nye versioner (fra 0.8.4).

---

## 🚀 Installation

1. Download installationsprogrammet fra [Releases](https://github.com/yunatype/yunatype/releases/latest), og installer det.
   - Windows: `Yunatype_<version>_x64-setup.exe`
   - macOS: `Yunatype_<version>_universal.dmg`
   - Filerne `.sig`, `.tar.gz` og `latest.json` på samme side bruges af appens automatiske opdateringer. Du behøver ikke at downloade dem.
2. Start Yunatype, og tilføj dine skrifttyper.
   - **Hele mapper**: klik på **＋** ud for "**Placeringer**" i menuen til venstre, og vælg mappen med dine skrifttyper (lokal, NAS, eksternt drev).
   - **Enkelte filer**: træk skrifttypefiler eller zip-filer ind i Yunatypes vindue. De havner i **Inbox**.
3. Find en skrifttype, og tryk på **Enter** for at aktivere den. Du kan også trække en skrifttype fra listen ind i et dokument i dit designprogram.

Hvis der vises en advarsel under installationen, så se [installationsdetaljer](#-installationsdetaljer).

---

## ✨ Funktioner

- **Ingen installation af skrifttyper i systemet**: skrifttyper er kun aktive, mens du bruger dem, og deaktiveres, når du afslutter Yunatype. Intet kopieres til systemets skrifttypemappe.
- **Hurtig visning af titusindvis af skrifttyper**: indlæs mapper fra lokale drev, NAS og eksterne drev, og søg efter navn, producent, tag og mere.
- **Integration med designprogrammer**: skrifttyper, der bruges i dokumenter i Photoshop, Illustrator, Figma og Affinity, aktiveres automatisk. Du kan også slippe en skrifttype på et dokument for at placere tekst.
- **Google Fonts** (valgfrit, slået fra som standard): vises i samme liste som dine egne skrifttyper; kun de familier, du aktiverer, bliver downloadet.
- **Sprog og temaer**: brugerfladen findes på 14 sprog, og der er 5 temaer at vælge imellem.
- **Automatiske opdateringer**: nye versioner downloades i baggrunden og installeres, når ingen skrifttyper er i brug, eller når du afslutter Yunatype.

---

## 💡 Anbefalet måde at bruge det på

Jeg (YUNA, udvikleren) bruger det selv sådan her.

- **Installér ikke skrifttyper i operativsystemet, men opbyg et skrifttypebibliotek på en NAS**: Saml skrifttyperne i en mappe på din NAS, og tilføj mappen under “Mapper” i Yunatype.
- **Brug dem kun, når du har brug for dem**: Aktivér de skrifttyper, du skal bruge, kun så længe du bruger dem. Yunatype er bygget til at være hurtig, selv når skrifttyperne ligger på en NAS.
- **Det samme på farten**: Hvis du når din NAS via et VPN som Tailscale, kan du bruge det helt normalt, også når du er ude.

---

## 🧭 Vinduet

| Område | Hvad det gør |
|---|---|
| Venstre menu | Filtrér efter Alle skrifttyper, Aktive skrifttyper, Favoritter, Samlinger, **Placeringer** (Inbox, dine mapper, Google Fonts) og mere. Klik på overskrifterne "Placeringer" og "Samlinger" for at folde dem sammen |
| Øverste række | "**Eksempeltekst ▾**": vælg eller redigér eksempelteksten i listen |
| Anden række | **Søgefelt**, sprogfilter, **Visning** (☰ liste / ▦ gitter), **Size** (tekststørrelse), ⚙ Indstillinger |
| Liste | Viser hver skrifttype med navn og eksempeltekst. Klik for at vælge, mellemrum for en stor visning |

---

## 📖 Sådan bruger du det

### Søg
- Skriv et skrifttypenavn, PostScript-navn, en producent osv. i søgefeltet; listen filtreres med det samme. Tryk på **Enter** for at gøre det, du har skrevet, til et søgefilter (chip).
- Mens du skriver, vises forslag til producenter, designere og stilarter over listen. Tryk på **↓** for at gå til forslagene, **← →** for at vælge et og **Enter** for at tilføje det som filter.
- **Esc** går ét trin tilbage, hver gang du trykker (forslag → markering → skrevet tekst → filtre → sprogfilter).
- **Sprogfilter**: japansk, forenklet og traditionelt kinesisk, koreansk, engelsk, rene latinske skrifttyper, kyrillisk og mere (du kan vælge flere).

### Se
- **Mellemrum**: åbner hurtigvisning med en stor visning, alle familiens vægte, tegnsættet og detaljer. ↑↓ skifter til forrige/næste skrifttype, ←→ skifter vægt.
- **Sammenlign**: markér flere skrifttyper, og tryk på mellemrum for at sammenligne dem side om side (op til 4).
- Vælg eksempelteksten under "Eksempeltekst ▾", eller skriv den i feltet. Brug knappen **Size** til tekststørrelsen og knappen **Visning** til antallet af kolonner.

### Brug
- **Enter**: aktiverer skrifttypen (tryk igen for at deaktivere). Ctrl+Enter (⌘+Enter på Mac) aktiverer hele familien.
- Træk en skrifttype fra listen ind i et dokument i dit designprogram for at placere eksempelteksten med den skrifttype (se [Integration med designprogrammer](#-integration-med-designprogrammer)).
- Skrifttyper, der bruges i dokumenter i dine designprogrammer, aktiveres automatisk, når du åbner dokumentet, og deaktiveres automatisk, når du lukker det.

### Organisér
- **Inbox**: træk skrifttyper ind i Yunatypes vindue, så havner de i **Inbox**. Både skrifttypefiler (`.ttf`, `.otf`, `.ttc`, `.otc`) og **zip-filer** med skrifttyper virker. Zip-filer pakkes automatisk ud, og skrifttyperne gemmes i Inbox sammen med licensen og andre dokumentationsfiler. Når du flytter skrifttyper til en placering, følger disse filer med i samme mappe. Flyt de skrifttyper, du kan lide, med "**Flyt til**" i genvejsmenuen, eller træk dem til en mappe under "Placeringer" i menuen til venstre. "**Slet**" sender skrifttyper, du ikke har brug for, til papirkurven. I Inbox kan du også slette med Delete-tasten (⌘+delete på Mac).

  <img src="../images/import.gif" width="800" alt="Når en skrifttypefil trækkes fra Stifinder ind i Yunatypes vindue, havner den i Inbox og kan slippes direkte i Photoshop">

- **Favoritter** (F), **tags** (T), **samlinger** (opret en med ＋ i menuen til venstre, og træk skrifttyper ind i den).

### Nyttige genveje

| Tast | Handling |
|---|---|
| `/`, Ctrl+F | Gå til søgefeltet |
| ↑↓ (W S) | Flyt markeringen op/ned. ↑ på første række går tilbage til søgefeltet |
| Mellemrum | Hurtigvisning |
| Enter | Aktivér / deaktivér |
| Ctrl+A | Markér alt |
| Ctrl+↑↓ | Skift tekststørrelse |
| Ctrl+←→ | Skift antal kolonner (liste ⇄ gitter) |
| E | Gå til feltet med eksempeltekst |
| Ctrl+W | Luk vinduet |
| ? | Vis listen over genveje |

På Mac skal du læse Ctrl som ⌘.

> [!TIP]
> Når du lukker vinduet, afsluttes Yunatype ikke. Programmet kører videre i meddelelsesområdet i Windows og i menulinjen på Mac, og integrationen med dine designprogrammer fortsætter. Klik på ikonet for at åbne vinduet igen. Vil du afslutte helt, så højreklik på ikonet (klik med to fingre på Mac), og vælg "**Afslut Yunatype**".

---

## 🎨 Integration med designprogrammer

| Program | Første opsætning | Aktiverer skrifttyper, når et dokument åbnes | Placér tekst ved at slippe |
|---|---|---|---|
| Photoshop (Windows) | Ingen (installationsprogrammet installerer udvidelsen) | ✓ | ✓ |
| Photoshop (macOS) | Tillad automatisering (én gang) | ✓ | ✓ |
| Illustrator (Windows) | Ingen (installationsprogrammet installerer udvidelsen) | ✓ | ✓ |
| Illustrator (macOS) | Installér udvidelsen (én gang) | ✓ | ✓ |
| Figma Desktop | Registrér plugin (én gang) | ✓ (plugin skal være åbent) | ✓ (plugin skal være åbent) |
| Affinity (3.2 eller nyere) | Slå MCP-serveren til (én gang) | ✓ | ✓ |

### Slip i dit designprogram for at placere tekst

<img src="../images/drop.gif" width="800" alt="Når en skrifttype fra Yunatypes liste trækkes ind i et Photoshop-dokument, placeres eksempelteksten med den skrifttype, hvor den slippes">

Træk de skrifttyper, du har valgt i listen, ind i et dokument i et af programmerne i tabellen ovenfor. Eksempelteksten fra listen placeres, hvor du slipper, med den skrifttype. Skrifttyper, der endnu ikke er aktive, aktiveres automatisk. Musemarkøren viser en ventemarkør, indtil skrifttypen er anvendt. Fortryd (Ctrl+Z / ⌘+Z) fjerner den placerede tekst.

### Photoshop / Illustrator
Når du åbner et dokument, finder Yunatype de skrifttyper, det bruger, og aktiverer dem automatisk (når du lukker dokumentet, deaktiveres kun de skrifttyper).

- Photoshop og Illustrator på Windows: installationsprogrammet installerer udvidelsen automatisk.
- Photoshop på macOS: der kræves ingen udvidelse. Første gang skal du give Yunatype tilladelse til at styre Adobe Photoshop under **Systemindstillinger ＞ Anonymitet & sikkerhed ＞ Automatisering**.
- Illustrator på macOS: klik én gang på "Geninstallér / opdatér udvidelsen" under **Indstillinger ＞ Integrationer** i Yunatype for at installere udvidelsen.
- Udvidelsen kører i baggrunden, uden at panelet skal være åbent. Vil du tjekke forbindelsen, så åbn **Vindue ＞ Udvidelser ＞ Yunatype** i programmet.

### Figma
Brug Figma Desktop-plugin'et "Yunatype". **Kun første gang** skal du sætte det op sådan her.

1. Åbn **Indstillinger ＞ Integrationer** i Yunatype, og klik på **"Åbn plugin-mappen"** i afsnittet "Integration med Figma-skrivebordsplugin" (mappen åbnes med `manifest.json` markeret).
2. Vælg **Plugins ＞ Development ＞ Import plugin from manifest...** i Figma Desktop, og vælg `manifest.json` i den mappe, du åbnede i trin 1 (du kan også indsætte den sti, du kopierede med "Kopiér stien til manifest.json", i filvælgeren).
3. Klik på "Kopiér" ud for **"Eksternt API-token"** i Indstillinger, indsæt det i tokenfeltet i Figma-plugin'et, og gem.

Sådan bruger du det:
- Når du har åbnet et dokument, så kør plugin'et (**Plugins ＞ Development ＞ Yunatype**; fra anden gang med Ctrl+Alt+P / ⌘+Option+P). Plugin'et har ingen knapper; det virker, så snart du kører det. Af de skrifttyper, der bruges i dokumentet, aktiveres dem, der findes i Yunatype, automatisk. De deaktiveres, når du lukker plugin'et.
- Mens plugin'et er åbent, kan du slippe valgte skrifttyper på dokumentet for at placere tekst.

### Affinity
Affinity (3.2 eller nyere) kræver intet plugin.

1. Slå **MCP-serveren** til i Affinitys indstillinger.
2. Genstart Affinity.

Fremover aktiveres skrifttyperne i de dokumenter, du åbner i Affinity, automatisk (og deaktiveres, når du lukker dem). Du kan tjekke status under **Indstillinger ＞ Integrationer** i Yunatype.

---

## 📥 Installationsdetaljer

| System | Fil, der skal downloades | Bemærkninger |
|---|---|---|
| Windows 10 / 11 (64-bit) | `Yunatype_<version>_x64-setup.exe` | Installationsprogrammet installerer også udvidelserne til Photoshop og Illustrator |
| macOS 11 eller nyere | `Yunatype_<version>_universal.dmg` | Kører på både Apple Silicon og Intel |

Begge findes under [Releases](https://github.com/yunatype/yunatype/releases/latest). Du behøver ikke at downloade filerne `.sig`, `.tar.gz` og `latest.json`. Ændringerne i hver version står på samme [Releases](https://github.com/yunatype/yunatype/releases)-side.

Når appen først er installeret, opdaterer den sig selv automatisk til nye versioner. Bruger du 0.8.3 eller ældre, skal du installere den nye version manuelt én gang.

### Windows
1. Download `Yunatype_<version>_x64-setup.exe` fra tabellen ovenfor.
2. Kør den downloadede fil. Vælg et sprog, læs licensaftalen, og accepter den for at starte installationen.

### macOS
1. Download `Yunatype_<version>_universal.dmg` fra tabellen ovenfor.
2. Åbn den downloadede DMG-fil, og træk `Yunatype` til `Applications` i det vindue, der vises.

### "Windows beskyttede din pc"
Yunatype er ikke kodesigneret (det kræver et betalt certifikat), så Windows SmartScreen kan vise en advarsel første gang, du kører det.

1. Klik på **"Flere oplysninger"** i advarslen.
2. Klik på **"Kør alligevel"**.

Hvis din browser siger, at filen "ikke downloades ofte", så vælg "Behold" for at fortsætte.

### macOS siger, at appen "ikke kan åbnes"
Yunatype er ikke notariseret af Apple, så macOS kan vise en advarsel første gang, du åbner det. Ordlyden afhænger af macOS-versionen, for eksempel "kan ikke åbnes, fordi udvikleren ikke kan bekræftes" eller "Apple kunne ikke bekræfte, at … er fri for malware".

1. Klik på **"OK"** for at lukke advarslen.
2. Åbn **Systemindstillinger ＞ Anonymitet & sikkerhed**, og klik på **"Åbn alligevel"** ud for Yunatype nederst i vinduet.
3. Klik på **"Åbn"** i den bekræftelse, der følger.

På macOS 12 eller ældre findes den samme knap under **Systemindstillinger ＞ Sikkerhed & anonymitet ＞ Generelt**.

### Afinstallation
- Windows: fjern Yunatype under **Indstillinger ＞ Apps**.
- macOS: flyt Yunatype fra `Applications` til papirkurven.

I begge tilfælde slettes skrifttyperne i de mapper, du har tilføjet under **Placeringer**, ikke.

> [!WARNING]
> Til sidst i afinstallationen på Windows bliver du spurgt, om Yunatype skal afinstalleres fuldstændigt. Vælger du **Ja**, slettes også skrifttyperne i Inbox og de skrifttyper, du har downloadet fra Google Fonts. Vil du beholde dem, så flyt dem først til en af dine mapper med **Flyt til**.

---

## 🛟 Fejlfinding

- **En aktiveret skrifttype vises ikke i Photoshop eller et andet program**: brug **"Diagnosticering" nederst på fanen "Detaljer"** i hurtigvisning (mellemrum). Den tjekker, om Windows genkender skrifttypen, om der er dubletter med samme navn osv. Hvis Windows genkender den, men programmet stadig ikke viser den, kan det hjælpe at genstarte Photoshop.
- **Listen er tom efter tilføjelse af skrifttyper**: listen vises automatisk, når importen er færdig. Hvis den ikke gør, så afslut Yunatype, og start det igen (du afslutter ved at højreklikke på ikonet i meddelelsesområdet i Windows eller i menulinjen på Mac).
- **Opdateringer**: nye versioner downloades i baggrunden og installeres, når ingen skrifttyper er i brug, eller når du afslutter Yunatype. Vil du opdatere med det samme, så klik på "Genstart og opdater nu" i meddelelsen.
- **Skrifttyper på en NAS kan ikke læses**: tjek netværksforbindelsen, og at mappen er tilgængelig.
- **En gul advarsel i Figma forsvinder ikke**: tryk én gang på Ctrl+R (genindlæs) på filfanen i Figma.
- **Figma-plugin'et viser "Appen er ikke startet"**: start Yunatype (efter cirka 2 sekunder skifter status til forbundet).
- **På Windows virker kun én af to skrifttyper med samme navn**: Windows genkender kun én skrifttype med samme familienavn, vægt og kursivindstilling. Yunatype giver dig besked, når du slipper sådan en skrifttype i et designprogram. Aktivér kun den, du vil bruge.

---

## 🔒 Privatliv

Yunatype indsamler og sender ikke dit navn, din e-mailadresse, navnene på dine skrifttyper eller placeringen af dine filer. Indstillinger og data gemmes kun på din computer (`%LOCALAPPDATA%\Yunatype` på Windows, `~/Library/Application Support/Yunatype` på macOS). Kommunikationen med Adobe-udvidelsen, Figma-plugin'et og Affinity foregår kun på din computer.

Yunatype opretter kun forbindelse til internettet i følgende tilfælde.

- **Brugsstatistik** (for at vide, hvilke funktioner der bruges): én gang om dagen sender Yunatype kun følgende: hvor ofte hver funktion bruges (søgning, hurtigvisning, sammenligning), antallet af fejl og nedbrud, antallet af skrifttyper og om du har japanske / forenklet kinesiske skrifttyper (i grove intervaller), Yunatype-versionen, operativsystemet, visningssproget, landet (ud fra systemets områdeindstilling), et tilfældigt id pr. enhed, datoen for første brug og hvor ofte familier fra Google Fonts' offentlige liste bruges. Navnene på dine skrifttyper, filplaceringer eller noget, der kan identificere dig, sendes ikke. Under forbindelsen når din IP-adresse serveren (serveren gemmer den ikke).
  - I områder, der kræver forudgående samtykke, som EU, Storbritannien, Schweiz, Korea og Brasilien (og når området er ukendt), **sendes intet, før du giver samtykke**. I andre områder begynder afsendelsen dagen efter, at meddelelseskortet er vist.
  - Du kan når som helst slå det fra under **Indstillinger ＞ Privatliv**. Her kan du også se, hvad der sendes, nulstille enhedens id og slette dataene på serveren.
- **Når Google Fonts er slået til** (slået fra som standard): Yunatype opretter forbindelse til Google (`fonts.google.com`), GitHub (`google/fonts`), `fonts.googleapis.com` og `raw.githubusercontent.com` for at hente skrifttypelisten og for at vise og downloade skrifttyper. Intervallet og antallet af samtidige forbindelser er begrænset for at holde antallet af forespørgsler nede. Oplysninger om dine skrifttyper sendes ikke (tegnene til visningen sendes). Når funktionen er slået fra, opretter Yunatype ikke forbindelse.
- **Søgning efter opdateringer**: ved start spørger Yunatype GitHub om den nyeste version (din IP-adresse når da GitHub). Du kan slå det fra med "Søg efter opdateringer ved start" under **Indstillinger ＞ Generelt ＞ Softwareopdateringer**.

---

## 📄 Licens

- **Gratis** at bruge for både privatpersoner og virksomheder, også til professionelt designarbejde (installation på firmacomputere er tilladt).
- Se [LICENSE](../LICENSE) for detaljer (licensaftale; den japanske tekst er gældende, den engelske tekst er en referenceoversættelse). Licenserne for den tredjepartssoftware, der bruges, findes i appen under **Indstillinger ＞ Generelt ＞ Licens**.

## 💬 Fejlrapporter og kontakt

Brug [Issues](https://github.com/yunatype/yunatype/issues) i dette GitHub-repository. Når du rapporterer en fejl, så angiv din Yunatype-version, versionen af dit operativsystem (Windows / macOS) og trinene til at genskabe fejlen.

---

> Denne oversættelse er lavet med hjælp fra AI. Den [japanske version](../README.md) er gældende.

Adobe, Photoshop og Illustrator er varemærker eller registrerede varemærker tilhørende Adobe Inc.; Figma tilhørende Figma, Inc.; Windows tilhørende Microsoft Corporation; og macOS tilhørende Apple Inc. Affinity og andre produktnavne er varemærker eller registrerede varemærker tilhørende deres respektive ejere. Yunatype er ikke tilknyttet eller godkendt af disse virksomheder.

Copyright (c) 2026 yunatype. All rights reserved.
