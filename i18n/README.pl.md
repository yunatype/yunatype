<div align="center">

<img src="../images/icon.png" alt="Ikona Yunatype" width="96">

# Yunatype

### Szybciej wybieraj fonty.

Darmowy menedżer fontów dla Windows i Maca

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | **Polski** | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Najnowsza wersja](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Darmowy](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Pobierz (najnowsza wersja)](https://github.com/yunatype/yunatype/releases/latest)** · [Wszystkie wersje i informacje o zmianach](https://github.com/yunatype/yunatype/releases)

Jeśli Yunatype Ci się podoba, wesprzyj projekt, klikając ⭐ **Star** (w prawym górnym rogu). To duża motywacja do dalszej pracy.<br>
Będzie nam też miło, jeśli zaobserwujesz [@hello_yuna_dev](https://x.com/hello_yuna_dev) na X.

<sub>Windows 10 / 11 (64-bit) · macOS 11 (Big Sur) lub nowszy (Apple Silicon i Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="Główne okno Yunatype: po lewej lokalizacje i kolekcje, po prawej fonty wyświetlone z tekstem przykładowym">

</div>

Aktywuj fonty, których potrzebujesz, tylko wtedy, gdy ich używasz (dynamiczna aktywacja). Zarządzaj dziesiątkami tysięcy fontów bez instalowania ich w systemie.

System pozostaje lekki, a menu fontów w Photoshopie i Illustratorze — przejrzyste. Wyszukuj, porównuj i przeciągaj font prosto na obszar roboczy aplikacji graficznej. Mniej stresu przy wyborze fontów i lżejsze eksperymentowanie w pracy projektowej.

> [!NOTE]
> Yunatype jest darmowy (kod źródłowy nie jest publiczny). To repozytorium służy do dystrybucji aplikacji oraz do zgłaszania błędów i zadawania pytań. Po jednorazowej instalacji aplikacja aktualizuje się automatycznie do nowych wersji (od 0.8.4).

---

## 🚀 Instalacja

1. Pobierz instalator z [Releases](https://github.com/yunatype/yunatype/releases/latest) i zainstaluj go.
   - Windows: `Yunatype_<wersja>_x64-setup.exe`
   - macOS: `Yunatype_<wersja>_universal.dmg`
   - Pliki `.sig`, `.tar.gz` i `latest.json` na tej samej stronie są używane przez automatyczne aktualizacje aplikacji. Nie musisz ich pobierać.
2. Uruchom Yunatype i dodaj swoje fonty.
   - **Całe foldery**: kliknij **＋** obok „**Lokalizacje**” w lewym menu i wybierz folder z fontami (lokalny, NAS, dysk zewnętrzny).
   - **Pojedyncze pliki**: przeciągnij pliki fontów lub pliki ZIP do okna Yunatype. Trafią do **Inbox**.
3. Znajdź font i naciśnij **Enter**, aby go aktywować. Możesz też przeciągnąć font z listy do dokumentu w aplikacji graficznej.

Jeśli podczas instalacji pojawi się ostrzeżenie, zobacz [szczegóły instalacji](#-szczegóły-instalacji).

---

## ✨ Funkcje

- **Bez instalowania fontów w systemie**: fonty są aktywne tylko wtedy, gdy ich używasz, i są dezaktywowane po zamknięciu Yunatype. Nic nie jest kopiowane do systemowego folderu fontów.
- **Szybki podgląd dziesiątek tysięcy fontów**: wczytuj foldery z dysków lokalnych, NAS i dysków zewnętrznych oraz wyszukuj po nazwie, producencie, tagu i nie tylko.
- **Integracja z aplikacjami graficznymi**: fonty używane w dokumentach Photoshopa, Illustratora, Figmy i Affinity są aktywowane automatycznie. Możesz też upuścić font na dokument, aby umieścić tekst.
- **Google Fonts** (opcjonalnie, domyślnie wyłączone): wyświetlane na tej samej liście co Twoje fonty; pobierane są tylko rodziny, które aktywujesz.
- **Języki i motywy**: interfejs jest dostępny w 14 językach, do wyboru jest 5 motywów.
- **Automatyczne aktualizacje**: nowe wersje są pobierane w tle i instalowane, gdy żaden font nie jest używany lub gdy zamykasz Yunatype.

---

## 💡 Polecany sposób używania

Ja (YUNA, twórca) używam go w ten sposób.

- **Zamiast instalować czcionki w systemie, zbuduj bibliotekę czcionek na NAS-ie**: zgromadź czcionki w folderze na NAS-ie i dodaj ten folder w sekcji „Foldery” w Yunatype.
- **Sięgaj po nie tylko wtedy, gdy są potrzebne**: włączaj potrzebne czcionki tylko na czas pracy. Yunatype został stworzony tak, by działać szybko, nawet gdy czcionki leżą na NAS-ie.
- **Tak samo poza biurkiem**: jeśli łączysz się z NAS-em przez VPN, np. Tailscale, możesz korzystać z programu normalnie także w podróży.

---

## 🧭 Okno

| Obszar | Do czego służy |
|---|---|
| Lewe menu | Filtrowanie według: Wszystkie fonty, Aktywne fonty, Ulubione, Kolekcje, **Lokalizacje** (Inbox, Twoje foldery, Google Fonts) i innych. Kliknij nagłówki „Lokalizacje” i „Kolekcje”, aby je zwinąć |
| Górny wiersz | „**Tekst przykładowy ▾**”: wybór lub edycja tekstu przykładowego wyświetlanego na liście |
| Drugi wiersz | **Pole wyszukiwania**, filtr języka, **Widok** (☰ lista / ▦ siatka), **Size** (rozmiar tekstu), ⚙ Preferencje |
| Lista | Pokazuje każdy font z nazwą i tekstem przykładowym. Kliknij, aby zaznaczyć, spacja wyświetla duży podgląd |

---

## 📖 Jak używać

### Wyszukiwanie
- Wpisz w polu wyszukiwania nazwę fontu, nazwę PostScript, producenta itp.; lista filtruje się na bieżąco. Naciśnij **Enter**, aby zamienić wpisany tekst w filtr wyszukiwania (etykietę).
- Podczas pisania nad listą pojawiają się podpowiedzi producentów, projektantów i stylów. Naciśnij **↓**, aby do nich przejść, **← →**, aby wybrać jedną, i **Enter**, aby dodać ją jako filtr.
- **Esc** cofa o jeden krok przy każdym naciśnięciu (podpowiedź → zaznaczenie → wpisany tekst → filtry → filtr języka).
- **Filtr języka**: japoński, chiński uproszczony i tradycyjny, koreański, angielski, fonty tylko łacińskie, cyrylica i inne (można wybrać kilka).

### Przeglądanie
- **Spacja**: otwiera szybki podgląd z dużym podglądem, wszystkimi grubościami rodziny, zestawem znaków i szczegółami. ↑↓ przełącza na poprzedni/następny font, ←→ zmienia grubość.
- **Porównywanie**: zaznacz kilka fontów i naciśnij spację, aby porównać je obok siebie (do 4).
- Tekst przykładowy wybierz w „Tekst przykładowy ▾” lub wpisz go w polu. Rozmiar tekstu zmienia przycisk **Size**, a liczbę kolumn — przycisk **Widok**.

### Używanie
- **Enter**: aktywuje font (ponowne naciśnięcie dezaktywuje). Ctrl+Enter (⌘+Enter na Macu) aktywuje całą rodzinę.
- Przeciągnij font z listy do dokumentu w aplikacji graficznej, aby umieścić tekst przykładowy w tym foncie (zobacz [Integracja z aplikacjami graficznymi](#-integracja-z-aplikacjami-graficznymi)).
- Fonty używane w dokumentach aplikacji graficznych są aktywowane automatycznie po otwarciu dokumentu i dezaktywowane automatycznie po jego zamknięciu.

### Porządkowanie
- **Inbox**: przeciągnij fonty do okna Yunatype, a trafią do **Inbox**. Działają zarówno pliki fontów (`.ttf`, `.otf`, `.ttc`, `.otc`), jak i **pliki ZIP**, które je zawierają. Pliki ZIP są rozpakowywane automatycznie, a fonty zapisywane w Inbox razem z licencją i innymi plikami dokumentacji. Gdy przenosisz fonty do lokalizacji, te pliki trafiają razem z nimi do tego samego folderu. Fonty, które Ci się podobają, przenieś za pomocą „**Przenieś do**” w menu kontekstowym lub przeciągając je na folder w „Lokalizacjach” w lewym menu. „**Usuń**” przenosi niepotrzebne fonty do kosza. W Inbox możesz też usuwać klawiszem Delete (⌘+delete na Macu).

  <img src="../images/import.gif" width="800" alt="Plik fontu przeciągnięty z Eksploratora plików do okna Yunatype trafia do Inbox i można go od razu upuścić w Photoshopie">

- **Ulubione** (F), **tagi** (T), **kolekcje** (utwórz kolekcję przyciskiem ＋ w lewym menu i przeciągnij do niej fonty).

### Przydatne skróty

| Klawisz | Działanie |
|---|---|
| `/`, Ctrl+F | Przejdź do pola wyszukiwania |
| ↑↓ (W S) | Przesuń zaznaczenie w górę/w dół. ↑ w pierwszym wierszu wraca do pola wyszukiwania |
| Spacja | Szybki podgląd |
| Enter | Aktywuj / dezaktywuj |
| Ctrl+A | Zaznacz wszystko |
| Ctrl+↑↓ | Zmień rozmiar tekstu |
| Ctrl+←→ | Zmień liczbę kolumn (lista ⇄ siatka) |
| E | Przejdź do pola tekstu przykładowego |
| Ctrl+W | Zamknij okno |
| ? | Pokaż listę skrótów |

Na Macu zamiast Ctrl używaj ⌘.

> [!TIP]
> Zamknięcie okna nie zamyka Yunatype. Aplikacja działa dalej w obszarze powiadomień w Windows i na pasku menu na Macu, a integracja z aplikacjami graficznymi pozostaje aktywna. Kliknij ikonę, aby ponownie otworzyć okno. Aby całkowicie zakończyć działanie, kliknij ikonę prawym przyciskiem myszy (dwoma palcami na Macu) i wybierz „**Zakończ Yunatype**”.

---

## 🎨 Integracja z aplikacjami graficznymi

| Aplikacja | Pierwsza konfiguracja | Aktywuje fonty po otwarciu dokumentu | Umieszczanie tekstu przez upuszczenie |
|---|---|---|---|
| Photoshop (Windows) | Brak (instalator instaluje rozszerzenie) | ✓ | ✓ |
| Photoshop (macOS) | Zezwolenie na automatyzację (jednorazowo) | ✓ | ✓ |
| Illustrator (Windows) | Brak (instalator instaluje rozszerzenie) | ✓ | ✓ |
| Illustrator (macOS) | Instalacja rozszerzenia (jednorazowo) | ✓ | ✓ |
| Figma Desktop | Rejestracja wtyczki (jednorazowo) | ✓ (wtyczka musi być otwarta) | ✓ (wtyczka musi być otwarta) |
| Affinity (3.2 lub nowszy) | Włączenie serwera MCP (jednorazowo) | ✓ | ✓ |

### Upuść w aplikacji graficznej, aby umieścić tekst

<img src="../images/drop.gif" width="800" alt="Po przeciągnięciu fontu z listy Yunatype do dokumentu Photoshopa tekst przykładowy zostaje umieszczony w tym foncie w miejscu upuszczenia">

Przeciągnij fonty zaznaczone na liście do dokumentu jednej z aplikacji z powyższej tabeli. Tekst przykładowy wyświetlany na liście zostanie umieszczony w miejscu upuszczenia, w tym foncie. Fonty, które nie są jeszcze aktywne, zostaną aktywowane automatycznie. Do czasu zastosowania fontu kursor myszy pokazuje wskaźnik oczekiwania. Cofnij (Ctrl+Z / ⌘+Z) usuwa umieszczony tekst.

### Photoshop / Illustrator
Po otwarciu dokumentu Yunatype wykrywa użyte w nim fonty i automatycznie je aktywuje (po zamknięciu dokumentu dezaktywowane są tylko te fonty).

- Photoshop i Illustrator w Windows: instalator automatycznie instaluje rozszerzenie.
- Photoshop w macOS: rozszerzenie nie jest potrzebne. Za pierwszym razem zezwól Yunatype na sterowanie programem Adobe Photoshop w **Ustawienia systemowe ＞ Prywatność i ochrona ＞ Automatyzacja**.
- Illustrator w macOS: jednorazowo kliknij „Zainstaluj ponownie / zaktualizuj rozszerzenie” w **Preferencje ＞ Integracje** w Yunatype, aby zainstalować rozszerzenie.
- Rozszerzenie działa w tle bez otwierania panelu. Aby sprawdzić połączenie, otwórz w aplikacji **Okno ＞ Rozszerzenia ＞ Yunatype**.

### Figma
Użyj wtyczki Figma Desktop „Yunatype”. **Tylko za pierwszym razem** skonfiguruj ją w ten sposób.

1. W Yunatype otwórz **Preferencje ＞ Integracje** i w sekcji „Integracja z wtyczką Figma dla komputerów” kliknij **„Otwórz folder wtyczki”** (folder otworzy się z zaznaczonym plikiem `manifest.json`).
2. W Figma Desktop wybierz **Plugins ＞ Development ＞ Import plugin from manifest...** i wskaż plik `manifest.json` z folderu otwartego w kroku 1 (możesz też wkleić w oknie wyboru pliku ścieżkę skopiowaną przyciskiem „Kopiuj ścieżkę do manifest.json”).
3. Kliknij „Kopiuj” obok **„Zewnętrzny token API”** w Preferencjach, wklej go w polu tokenu we wtyczce Figmy i zapisz.

Jak używać:
- Po otwarciu dokumentu uruchom wtyczkę (**Plugins ＞ Development ＞ Yunatype**; od drugiego razu Ctrl+Alt+P / ⌘+Option+P). Wtyczka nie ma przycisków; działa od razu po uruchomieniu. Spośród fontów użytych w dokumencie te, które są w Yunatype, zostaną aktywowane automatycznie. Po zamknięciu wtyczki zostaną dezaktywowane.
- Dopóki wtyczka jest otwarta, możesz upuszczać zaznaczone fonty na dokument, aby umieszczać tekst.

### Affinity
Affinity (3.2 lub nowszy) nie wymaga wtyczki.

1. Włącz **serwer MCP** w ustawieniach Affinity.
2. Uruchom ponownie Affinity.

Od teraz fonty dokumentów otwartych w Affinity są aktywowane automatycznie (i dezaktywowane po ich zamknięciu). Stan możesz sprawdzić w **Preferencje ＞ Integracje** w Yunatype.

---

## 📥 Szczegóły instalacji

| System | Plik do pobrania | Uwagi |
|---|---|---|
| Windows 10 / 11 (64-bit) | `Yunatype_<wersja>_x64-setup.exe` | Instalator instaluje też rozszerzenia dla Photoshopa i Illustratora |
| macOS 11 lub nowszy | `Yunatype_<wersja>_universal.dmg` | Działa na Apple Silicon i Intel |

Oba pliki znajdziesz w [Releases](https://github.com/yunatype/yunatype/releases/latest). Plików `.sig`, `.tar.gz` i `latest.json` nie musisz pobierać. Zmiany w każdej wersji są opisane na tej samej stronie [Releases](https://github.com/yunatype/yunatype/releases).

Po jednorazowej instalacji aplikacja aktualizuje się automatycznie do nowych wersji. Jeśli używasz wersji 0.8.3 lub starszej, zainstaluj nową wersję ręcznie jeden raz.

### Windows
1. Pobierz `Yunatype_<wersja>_x64-setup.exe` z powyższej tabeli.
2. Uruchom pobrany plik. Wybierz język, przeczytaj umowę licencyjną i zaakceptuj ją, aby rozpocząć instalację.

### macOS
1. Pobierz `Yunatype_<wersja>_universal.dmg` z powyższej tabeli.
2. Otwórz pobrany plik DMG i w oknie, które się pojawi, przeciągnij `Yunatype` do `Applications`.

### „System Windows ochronił Twój komputer”
Yunatype nie ma podpisu kodu (wymaga to płatnego certyfikatu), dlatego przy pierwszym uruchomieniu Windows SmartScreen może wyświetlić ostrzeżenie.

1. Kliknij w ostrzeżeniu **„Więcej informacji”**.
2. Kliknij **„Uruchom mimo to”**.

Jeśli przeglądarka poinformuje, że plik „nie jest często pobierany”, wybierz „Zachowaj”, aby kontynuować.

### macOS informuje, że aplikacji „nie można otworzyć”
Yunatype nie jest notaryzowany przez Apple, dlatego przy pierwszym otwarciu macOS może wyświetlić ostrzeżenie. Treść zależy od wersji macOS, na przykład „nie można otworzyć, ponieważ nie można zweryfikować dewelopera” lub „Apple nie może sprawdzić, czy … nie zawiera złośliwego oprogramowania”.

1. Kliknij w ostrzeżeniu **„Gotowe”** (lub „OK”), aby je zamknąć.
2. Otwórz **Ustawienia systemowe ＞ Prywatność i ochrona** i kliknij **„Otwórz mimo to”** obok Yunatype w dolnej części okna.
3. Kliknij **„Otwórz”** w potwierdzeniu, które się pojawi.

W macOS 12 lub starszym ten sam przycisk znajduje się w **Preferencje systemowe ＞ Ochrona i prywatność ＞ Ogólne**.

### Odinstalowanie
- Windows: usuń Yunatype w **Ustawienia ＞ Aplikacje**.
- macOS: przenieś Yunatype z `Applications` do Kosza.

W obu przypadkach fonty w folderach dodanych do **Lokalizacje** nie są usuwane.

> [!WARNING]
> Na końcu odinstalowywania w systemie Windows pojawi się pytanie, czy całkowicie odinstalować Yunatype. Jeśli wybierzesz **Tak**, usunięte zostaną również fonty z Inbox oraz fonty pobrane z Google Fonts. Aby je zachować, najpierw przenieś je do jednego ze swoich folderów za pomocą **Przenieś do**.

---

## 🛟 Rozwiązywanie problemów

- **Aktywowany font nie pojawia się w Photoshopie ani innej aplikacji**: użyj **„Diagnostyka” na samym dole karty „Szczegóły”** w szybkim podglądzie (spacja). Sprawdza ona, czy Windows rozpoznaje font, czy nie ma zduplikowanych fontów o tej samej nazwie itp. Jeśli Windows go rozpoznaje, a aplikacja nadal go nie pokazuje, może pomóc ponowne uruchomienie Photoshopa.
- **Lista jest pusta po dodaniu fontów**: lista pojawia się automatycznie po zakończeniu importu. Jeśli się nie pojawi, zamknij Yunatype i uruchom go ponownie (aby zamknąć, kliknij prawym przyciskiem myszy ikonę w obszarze powiadomień w Windows lub na pasku menu na Macu).
- **Aktualizacje**: nowe wersje są pobierane w tle i instalowane, gdy żaden font nie jest używany lub gdy zamykasz Yunatype. Aby zaktualizować od razu, kliknij w powiadomieniu „Uruchom ponownie i zaktualizuj”.
- **Nie można odczytać fontów z NAS**: sprawdź połączenie sieciowe i dostęp do folderu.
- **Żółte ostrzeżenie w Figmie nie znika**: naciśnij raz Ctrl+R (odśwież) na karcie pliku w Figmie.
- **Wtyczka Figmy pokazuje „Aplikacja nie jest uruchomiona”**: uruchom Yunatype (po około 2 sekundach stan zmieni się na połączony).
- **W Windows działa tylko jeden z dwóch fontów o tej samej nazwie**: Windows rozpoznaje tylko jeden font o tej samej nazwie rodziny, grubości i ustawieniu kursywy. Yunatype poinformuje Cię o tym, gdy upuścisz taki font w aplikacji graficznej. Aktywuj tylko ten, którego chcesz używać.

---

## 🔒 Prywatność

Yunatype nie zbiera ani nie wysyła Twojego imienia i nazwiska, adresu e-mail, nazw Twoich fontów ani lokalizacji Twoich plików. Ustawienia i dane są przechowywane wyłącznie na Twoim komputerze (`%LOCALAPPDATA%\Yunatype` w Windows, `~/Library/Application Support/Yunatype` w macOS). Komunikacja z rozszerzeniem Adobe, wtyczką Figmy i Affinity odbywa się wyłącznie na Twoim komputerze.

Yunatype łączy się z internetem tylko w następujących przypadkach.

- **Statystyki użytkowania** (aby wiedzieć, które funkcje są używane): raz dziennie Yunatype wysyła tylko: jak często używana jest każda funkcja (wyszukiwanie, szybki podgląd, porównywanie), liczbę błędów i awarii, liczbę fontów oraz to, czy masz fonty japońskie / chińskie uproszczone (w przybliżonych przedziałach), wersję Yunatype, system operacyjny, język interfejsu, kraj (z ustawień regionu systemu), losowy identyfikator przypisany do każdego urządzenia, datę pierwszego użycia oraz to, jak często używane są rodziny z publicznej listy Google Fonts. Nie wysyła nazw Twoich fontów, lokalizacji plików ani niczego, co mogłoby Cię zidentyfikować. Podczas połączenia Twój adres IP dociera do serwera (serwer go nie przechowuje).
  - W regionach wymagających uprzedniej zgody, takich jak UE, Wielka Brytania, Szwajcaria, Korea i Brazylia (oraz gdy region jest nieznany), **nic nie jest wysyłane, dopóki nie wyrazisz zgody**. W pozostałych regionach wysyłanie zaczyna się dzień po wyświetleniu karty z informacją.
  - Możesz to w każdej chwili wyłączyć w **Preferencje ＞ Prywatność**. Tam możesz też sprawdzić, co jest wysyłane, zresetować identyfikator urządzenia i usunąć dane z serwera.
- **Gdy włączone jest Google Fonts** (domyślnie wyłączone): Yunatype łączy się z Google (`fonts.google.com`), GitHubem (`google/fonts`), `fonts.googleapis.com` i `raw.githubusercontent.com`, aby pobrać listę fontów oraz wyświetlać podglądy i pobierać fonty. Odstęp między połączeniami i liczba jednoczesnych połączeń są ograniczone, aby zmniejszyć liczbę żądań. Informacje o Twoich fontach nie są wysyłane (znaki użyte w podglądach są). Gdy funkcja jest wyłączona, Yunatype się nie łączy.
- **Sprawdzanie aktualizacji**: przy uruchomieniu Yunatype pyta GitHub o najnowszą wersję (Twój adres IP dociera wtedy do GitHuba). Możesz to wyłączyć opcją „Sprawdzaj aktualizacje przy uruchomieniu” w **Preferencje ＞ Ogólne ＞ Aktualizacje oprogramowania**.

---

## 📄 Licencja

- Korzystanie jest **darmowe** dla osób prywatnych i firm, także przy pracy zawodowej (instalacja na komputerach firmowych jest dozwolona).
- Szczegóły znajdziesz w [LICENSE](../LICENSE) (umowa licencyjna; wiążący jest tekst japoński, tekst angielski jest tłumaczeniem pomocniczym). Licencje używanego oprogramowania innych firm znajdziesz w aplikacji w **Preferencje ＞ Ogólne ＞ Licencja**.

## 💬 Zgłaszanie błędów i kontakt

Korzystaj z [Issues](https://github.com/yunatype/yunatype/issues) w tym repozytorium GitHub. Zgłaszając błąd, podaj wersję Yunatype, wersję systemu (Windows / macOS) oraz kroki pozwalające odtworzyć problem.

---

> To tłumaczenie powstało przy pomocy AI. Wiążąca jest [wersja japońska](../README.md).

Adobe, Photoshop i Illustrator są znakami towarowymi lub zastrzeżonymi znakami towarowymi Adobe Inc.; Figma — Figma, Inc.; Windows — Microsoft Corporation; a macOS — Apple Inc. Affinity i inne nazwy produktów są znakami towarowymi lub zastrzeżonymi znakami towarowymi ich właścicieli. Yunatype nie jest powiązany z tymi firmami ani przez nie zatwierdzony.

Copyright (c) 2026 yunatype. All rights reserved.
