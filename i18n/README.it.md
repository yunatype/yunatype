<div align="center">

<img src="../images/icon.png" alt="Icona di Yunatype" width="96">

# Yunatype

### Scegli i tuoi font più velocemente.

Un gestore di font gratuito per Windows e Mac

[日本語](../README.md) | [English](README.en.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | **Italiano** | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Polski](README.pl.md) | [Русский](README.ru.md) | [Dansk](README.da.md)

</div>

https://github.com/user-attachments/assets/2be714ca-6951-4589-8204-d345663d3bae

<div align="center">

[![Ultima versione](https://badgen.net/github/release/yunatype/yunatype?label=release&color=orange)](https://github.com/yunatype/yunatype/releases/latest)
![Windows 10 / 11](https://badgen.net/badge/Windows/10%20%2F%2011/0078D4)
![macOS 11+](https://badgen.net/badge/macOS/11%2B/555555)
![Gratuito](https://badgen.net/badge/price/free/2ea44f)
[![X @hello_yuna_dev](https://badgen.net/badge/icon/@hello_yuna_dev?icon=x&label&color=000)](https://x.com/hello_yuna_dev)

**[Scarica (ultima versione)](https://github.com/yunatype/yunatype/releases/latest)** · [Tutte le versioni e le note di rilascio](https://github.com/yunatype/yunatype/releases)

Se Yunatype ti piace, sostienilo con una ⭐ **Star** (in alto a destra). Per lo sviluppo è un grande incoraggiamento.<br>
Ci farebbe piacere anche se seguissi [@hello_yuna_dev](https://x.com/hello_yuna_dev) su X.

<sub>Windows 10 / 11 (64 bit) · macOS 11 (Big Sur) o successivo (Apple Silicon e Intel)</sub>

<br>

<img src="../images/hero.jpg" width="800" alt="La finestra principale di Yunatype: posizioni e raccolte a sinistra, i font mostrati con un testo di esempio a destra">

</div>

Attiva i font che ti servono, solo quando li usi (attivazione dinamica). Gestisci decine di migliaia di font senza installarli nel sistema.

Il sistema resta leggero e i menu dei font di Photoshop e Illustrator restano ordinati. Cerca, confronta e trascina un font direttamente sulla tela della tua app di grafica. Meno stress nella scelta dei font e prove più leggere nel tuo lavoro di design.

> [!NOTE]
> Yunatype è gratuito (il codice sorgente non è pubblico). Questo repository serve a distribuire l’app e a raccogliere segnalazioni di bug e domande. Una volta installata, l’app si aggiorna automaticamente alle nuove versioni (dalla 0.8.4 in poi).

---

## 🚀 Installazione

1. Scarica il programma di installazione da [Releases](https://github.com/yunatype/yunatype/releases/latest) e installalo.
   - Windows: `Yunatype_<versione>_x64-setup.exe`
   - macOS: `Yunatype_<versione>_universal.dmg`
   - I file `.sig`, `.tar.gz` e `latest.json` nella stessa pagina servono agli aggiornamenti automatici dell’app. Non è necessario scaricarli.
2. Avvia Yunatype e aggiungi i tuoi font.
   - **Cartelle intere**: fai clic su **＋** accanto a «**Posizioni**» nel menu a sinistra e scegli la cartella che contiene i tuoi font (locale, NAS, disco esterno).
   - **Singoli file**: trascina file di font o file ZIP nella finestra di Yunatype. Finiranno nella **Inbox**.
3. Trova un font e premi **Invio** per attivarlo. Puoi anche trascinare un font dall’elenco in un documento della tua app di grafica.

Se durante l’installazione compare un avviso, consulta i [dettagli di installazione](#-dettagli-di-installazione).

---

## ✨ Funzionalità

- **Nessuna installazione dei font nel sistema**: i font sono attivi solo finché li usi e vengono disattivati quando esci da Yunatype. Nulla viene copiato nella cartella dei font del sistema.
- **Anteprima rapida di decine di migliaia di font**: carica cartelle locali, su NAS o su dischi esterni e cerca per nome, fonderia, tag e altro.
- **Integrazione con le app di grafica**: i font usati nei documenti di Photoshop, Illustrator, Figma e Affinity vengono attivati automaticamente. Puoi anche trascinare un font su un documento per inserire del testo.
- **Google Fonts** (facoltativo, disattivato per impostazione predefinita): compaiono nello stesso elenco dei tuoi font; vengono scaricate solo le famiglie che attivi.
- **Lingue e temi**: l’interfaccia è disponibile in 14 lingue, con 5 temi tra cui scegliere.
- **Aggiornamenti automatici**: le nuove versioni vengono scaricate in background e installate quando nessun font è in uso o quando esci da Yunatype.

---

## 💡 Modo d’uso consigliato

Io (YUNA, lo sviluppatore) lo uso così.

- **Non installare i font nel sistema, ma creare una libreria di font su un NAS**: raccogli i font in una cartella del NAS e aggiungila in «Cartelle» di Yunatype.
- **Consultarli solo quando servono**: attiva i font che ti servono solo per il tempo in cui li usi. Yunatype è fatto per restare veloce anche quando i font sono su un NAS.
- **Lo stesso anche fuori sede**: se raggiungi il NAS con una VPN come Tailscale, puoi usarlo normalmente anche quando sei fuori.

---

## 🧭 La finestra

| Area | Cosa fa |
|---|---|
| Menu a sinistra | Filtra per Tutti i font, Font attivi, Preferiti, Raccolte, **Posizioni** (Inbox, le tue cartelle, Google Fonts) e altro. Fai clic sulle intestazioni «Posizioni» e «Raccolte» per comprimerle |
| Riga superiore | «**Testo di esempio ▾**»: scegli o modifica il testo di esempio mostrato nell’elenco |
| Seconda riga | **Campo di ricerca**, filtro per lingua, **Vista** (☰ elenco / ▦ griglia), **Size** (dimensione del testo), ⚙ Preferenze |
| Elenco | Mostra ogni font con il nome e un testo di esempio. Fai clic per selezionare, Spazio per un’anteprima grande |

---

## 📖 Come si usa

### Cercare
- Digita nel campo di ricerca un nome di font, un nome PostScript, una fonderia e così via; l’elenco si filtra mentre scrivi. Premi **Invio** per trasformare il testo digitato in un filtro di ricerca (chip).
- Mentre digiti, sopra l’elenco compaiono suggerimenti per fonderie, designer e stili. Premi **↓** per raggiungerli, **← →** per sceglierne uno e **Invio** per aggiungerlo come filtro.
- **Esc** torna indietro di un passo a ogni pressione (suggerimento → selezione → testo digitato → filtri → filtro per lingua).
- **Filtro per lingua**: giapponese, cinese semplificato e tradizionale, coreano, inglese, font solo latini, cirillico e altro (puoi sceglierne più di uno).

### Guardare
- **Spazio**: apre l’anteprima rapida con un’anteprima grande, tutti i pesi della famiglia, il set di caratteri e i dettagli. ↑↓ passa al font precedente/successivo, ←→ cambia peso.
- **Confrontare**: seleziona più font e premi Spazio per confrontarli affiancati (fino a 4).
- Scegli il testo di esempio da «Testo di esempio ▾» o digitalo nel campo. Usa il pulsante **Size** per la dimensione del testo e il pulsante **Vista** per il numero di colonne.

### Usare
- **Invio**: attiva il font (premi di nuovo per disattivarlo). Ctrl+Invio (⌘+Invio su Mac) attiva l’intera famiglia.
- Trascina un font dall’elenco in un documento della tua app di grafica per inserire il testo di esempio con quel font (vedi [Integrazione con le app di grafica](#-integrazione-con-le-app-di-grafica)).
- I font usati nei documenti delle tue app di grafica vengono attivati automaticamente all’apertura del documento e disattivati automaticamente alla chiusura.

### Organizzare
- **Inbox**: trascina i font nella finestra di Yunatype e finiranno nella **Inbox**. Funzionano sia i file di font (`.ttf`, `.otf`, `.ttc`, `.otc`) sia i **file ZIP** che li contengono. I file ZIP vengono estratti automaticamente e i font vengono salvati nella Inbox insieme alla licenza e agli altri file di documentazione. Quando sposti i font in una posizione, quei file li seguono nella stessa cartella. Sposta i font che ti piacciono con «**Sposta in**» nel menu contestuale, oppure trascinandoli su una cartella sotto «Posizioni» nel menu a sinistra. «**Elimina**» sposta nel cestino i font che non ti servono. Nella Inbox puoi eliminare anche con il tasto Canc (⌘+delete su Mac).

  <img src="../images/import.gif" width="800" alt="Trascinando un file di font da Esplora file nella finestra di Yunatype, il font entra nella Inbox e può essere trascinato direttamente in Photoshop">

- **Preferiti** (F), **tag** (T), **raccolte** (creane una con ＋ nel menu a sinistra e trascinaci dentro i font).

### Scorciatoie utili

| Tasto | Azione |
|---|---|
| `/`, Ctrl+F | Vai al campo di ricerca |
| ↑↓ (W S) | Sposta la selezione su/giù. ↑ sulla prima riga torna al campo di ricerca |
| Spazio | Anteprima rapida |
| Invio | Attiva / disattiva |
| Ctrl+A | Seleziona tutto |
| Ctrl+↑↓ | Cambia la dimensione del testo |
| Ctrl+←→ | Cambia il numero di colonne (elenco ⇄ griglia) |
| E | Vai al campo del testo di esempio |
| Ctrl+W | Chiudi la finestra |
| ? | Mostra l’elenco delle scorciatoie |

Su Mac, sostituisci Ctrl con ⌘.

> [!TIP]
> Chiudere la finestra non chiude Yunatype. Continua a funzionare nell’area di notifica su Windows e nella barra dei menu su Mac, e l’integrazione con le app di grafica resta attiva. Fai clic sull’icona per riaprire la finestra. Per uscire del tutto, fai clic destro sull’icona (clic con due dita su Mac) e scegli «**Esci da Yunatype**».

---

## 🎨 Integrazione con le app di grafica

| App | Configurazione iniziale | Attiva i font all’apertura di un documento | Inserire testo trascinando |
|---|---|---|---|
| Photoshop (Windows) | Nessuna (il programma di installazione installa l’estensione) | ✓ | ✓ |
| Photoshop (macOS) | Consentire l’automazione (una volta) | ✓ | ✓ |
| Illustrator (Windows) | Nessuna (il programma di installazione installa l’estensione) | ✓ | ✓ |
| Illustrator (macOS) | Installare l’estensione (una volta) | ✓ | ✓ |
| Figma Desktop | Registrare il plugin (una volta) | ✓ (il plugin deve essere aperto) | ✓ (il plugin deve essere aperto) |
| Affinity (3.2 o successivo) | Attivare il server MCP (una volta) | ✓ | ✓ |

### Trascinare nella tua app di grafica per inserire testo

<img src="../images/drop.gif" width="800" alt="Trascinando un font dall’elenco di Yunatype su un documento di Photoshop, il testo di esempio viene inserito con quel font nel punto di rilascio">

Trascina i font selezionati nell’elenco su un documento di una delle app della tabella qui sopra. Il testo di esempio mostrato nell’elenco viene inserito nel punto di rilascio, con quel font. I font non ancora attivi vengono attivati automaticamente. Il puntatore del mouse mostra un indicatore di attesa finché il font non viene applicato. Annulla (Ctrl+Z / ⌘+Z) rimuove il testo inserito.

### Photoshop / Illustrator
Quando apri un documento, Yunatype rileva i font usati e li attiva automaticamente (quando chiudi il documento, vengono disattivati solo quei font).

- Photoshop e Illustrator su Windows: il programma di installazione installa l’estensione automaticamente.
- Photoshop su macOS: non serve alcuna estensione. La prima volta, consenti a Yunatype di controllare Adobe Photoshop in **Impostazioni di Sistema ＞ Privacy e sicurezza ＞ Automazione**.
- Illustrator su macOS: una sola volta, fai clic su «Reinstalla / aggiorna l’estensione» in **Preferenze ＞ Integrazioni** di Yunatype per installare l’estensione.
- L’estensione funziona in background senza aprire il pannello. Per controllare la connessione, apri **Finestra ＞ Estensioni ＞ Yunatype** nell’app.

### Figma
Usa il plugin di Figma Desktop «Yunatype». **Solo la prima volta**, configuralo così.

1. In Yunatype, apri **Preferenze ＞ Integrazioni** e fai clic su **«Apri la cartella del plugin»** nella sezione «Integrazione con il plugin Figma per desktop» (la cartella si apre con `manifest.json` selezionato).
2. In Figma Desktop, scegli **Plugins ＞ Development ＞ Import plugin from manifest...** e seleziona il `manifest.json` della cartella aperta al passo 1 (puoi anche incollare nella finestra di dialogo il percorso copiato con «Copia il percorso di manifest.json»).
3. Fai clic su «Copia» accanto a **«Token API esterno»** nelle Preferenze, incollalo nel campo del token del plugin di Figma e salva.

Come si usa:
- Dopo aver aperto un documento, avvia il plugin (**Plugins ＞ Development ＞ Yunatype**; dalla seconda volta, Ctrl+Alt+P / ⌘+Option+P). Il plugin non ha pulsanti; funziona non appena lo avvii. Tra i font usati nel documento, quelli presenti in Yunatype vengono attivati automaticamente. Vengono disattivati quando chiudi il plugin.
- Finché il plugin è aperto, puoi trascinare i font selezionati sul documento per inserire del testo.

### Affinity
Affinity (3.2 o successivo) non richiede alcun plugin.

1. Attiva il **server MCP** nelle impostazioni di Affinity.
2. Riavvia Affinity.

Da questo momento, i font dei documenti aperti in Affinity vengono attivati automaticamente (e disattivati alla chiusura). Puoi controllare lo stato in **Preferenze ＞ Integrazioni** di Yunatype.

---

## 📥 Dettagli di installazione

| Sistema | File da scaricare | Note |
|---|---|---|
| Windows 10 / 11 (64 bit) | `Yunatype_<versione>_x64-setup.exe` | Il programma di installazione installa anche le estensioni per Photoshop e Illustrator |
| macOS 11 o successivo | `Yunatype_<versione>_universal.dmg` | Funziona su Apple Silicon e Intel |

Entrambi si trovano su [Releases](https://github.com/yunatype/yunatype/releases/latest). Non è necessario scaricare i file `.sig`, `.tar.gz` e `latest.json`. Le modifiche di ogni versione sono elencate nella stessa pagina [Releases](https://github.com/yunatype/yunatype/releases).

Una volta installata, l’app si aggiorna automaticamente alle nuove versioni. Se usi la 0.8.3 o una versione precedente, installa la nuova versione manualmente una volta.

### Windows
1. Scarica `Yunatype_<versione>_x64-setup.exe` dalla tabella qui sopra.
2. Esegui il file scaricato. Scegli una lingua, leggi il contratto di licenza e accettalo per avviare l’installazione.

### macOS
1. Scarica `Yunatype_<versione>_universal.dmg` dalla tabella qui sopra.
2. Apri il DMG scaricato e, nella finestra che compare, trascina `Yunatype` su `Applications`.

### «Windows ha protetto il PC»
Yunatype non ha la firma del codice (richiede un certificato a pagamento), quindi Windows SmartScreen potrebbe mostrare un avviso al primo avvio.

1. Fai clic su **«Ulteriori informazioni»** nell’avviso.
2. Fai clic su **«Esegui comunque»**.

Se il browser segnala che il file «non viene scaricato comunemente», scegli «Mantieni» per continuare.

### macOS dice che l’app «non può essere aperta»
Yunatype non è autenticato (notarizzato) da Apple, quindi macOS potrebbe mostrare un avviso alla prima apertura. Il testo dipende dalla versione di macOS, ad esempio «non può essere aperto perché lo sviluppatore non può essere verificato» oppure «Apple non può verificare che … sia privo di malware».

1. Fai clic su **«Fine»** (oppure «OK») per chiudere l’avviso.
2. Apri **Impostazioni di Sistema ＞ Privacy e sicurezza** e fai clic su **«Apri comunque»** accanto a Yunatype, nella parte bassa della finestra.
3. Fai clic su **«Apri»** nella conferma che segue.

Su macOS 12 o precedente, lo stesso pulsante si trova in **Preferenze di Sistema ＞ Sicurezza e Privacy ＞ Generali**.

### Disinstallazione
- Windows: rimuovi Yunatype da **Impostazioni ＞ App**.
- macOS: sposta Yunatype da `Applications` al Cestino.

In entrambi i casi, i font nelle cartelle aggiunte a **Posizioni** non vengono eliminati.

> [!WARNING]
> Alla fine della disinstallazione su Windows, ti viene chiesto se disinstallare completamente Yunatype. Se scegli **Sì**, vengono eliminati anche i font nell’Inbox e quelli scaricati da Google Fonts. Per conservarli, spostali prima in una delle tue cartelle con **Sposta in**.

---

## 🛟 Risoluzione dei problemi

- **Un font attivato non compare in Photoshop o in un’altra app**: usa **«Diagnostica», in fondo alla scheda «Dettagli»** dell’anteprima rapida (Spazio). Controlla se Windows riconosce il font, se ci sono font duplicati con lo stesso nome e così via. Se Windows lo riconosce ma l’app continua a non mostrarlo, riavviare Photoshop può aiutare.
- **L’elenco è vuoto dopo aver aggiunto i font**: l’elenco compare automaticamente al termine dell’importazione. Se non compare, esci da Yunatype e riavvialo (per uscire, fai clic destro sull’icona nell’area di notifica su Windows o nella barra dei menu su Mac).
- **Aggiornamenti**: le nuove versioni vengono scaricate in background e installate quando nessun font è in uso o quando esci da Yunatype. Per aggiornare subito, fai clic su «Riavvia e aggiorna ora» nella notifica.
- **Non è possibile leggere i font su un NAS**: controlla la connessione di rete e che la cartella sia accessibile.
- **Un avviso giallo in Figma non scompare**: premi una volta Ctrl+R (ricarica) nella scheda del file di Figma.
- **Il plugin di Figma mostra «App non avviata»**: avvia Yunatype (lo stato passa a connesso in circa 2 secondi).
- **Su Windows funziona solo uno di due font con lo stesso nome**: Windows riconosce un solo font con lo stesso nome di famiglia, peso e impostazione del corsivo. Yunatype te lo segnala quando trascini un font del genere in un’app di grafica. Attiva solo quello che vuoi usare.

---

## 🔒 Privacy

Yunatype non raccoglie né invia il tuo nome, il tuo indirizzo email, i nomi dei tuoi font o la posizione dei tuoi file. Impostazioni e dati vengono salvati solo sul tuo computer (`%LOCALAPPDATA%\Yunatype` su Windows, `~/Library/Application Support/Yunatype` su macOS). La comunicazione con l’estensione Adobe, il plugin di Figma e Affinity resta sul tuo computer.

Yunatype si connette a Internet solo nei casi seguenti.

- **Statistiche di utilizzo** (per sapere quali funzioni vengono usate): una volta al giorno, Yunatype invia solo quanto segue: quante volte viene usata ogni funzione (ricerca, anteprima rapida, confronto), il numero di errori e arresti anomali, il numero di font e la presenza o meno di font giapponesi / in cinese semplificato (in fasce approssimative), la versione di Yunatype, il sistema operativo, la lingua dell’interfaccia, il paese (dall’impostazione della regione del sistema), un ID casuale assegnato a ogni dispositivo, la data del primo utilizzo e quante volte vengono usate le famiglie dell’elenco pubblico di Google Fonts. Non invia i nomi dei tuoi font, la posizione dei file né nulla che possa identificarti. Durante la connessione il tuo indirizzo IP raggiunge il server (il server non lo conserva).
  - Nelle regioni che richiedono un consenso preventivo, come l’UE, il Regno Unito, la Svizzera, la Corea e il Brasile (e quando la regione non è nota), **non viene inviato nulla finché non dai il consenso**. Nelle altre regioni, l’invio inizia il giorno dopo la visualizzazione della scheda informativa.
  - Puoi disattivarle in qualsiasi momento in **Preferenze ＞ Privacy**. Lì puoi anche vedere cosa viene inviato, reimpostare l’ID del dispositivo ed eliminare i dati sul server.
- **Quando Google Fonts è attivo** (disattivato per impostazione predefinita): Yunatype si connette a Google (`fonts.google.com`), GitHub (`google/fonts`), `fonts.googleapis.com` e `raw.githubusercontent.com` per ottenere l’elenco dei font e per mostrarne l’anteprima e scaricarli. L’intervallo e il numero di connessioni simultanee sono limitati per ridurre le richieste. Le informazioni sui tuoi font non vengono inviate (i caratteri usati per le anteprime sì). Quando è disattivato, Yunatype non si connette.
- **Controllo degli aggiornamenti**: all’avvio, Yunatype chiede a GitHub l’ultima versione (il tuo indirizzo IP raggiunge GitHub). Puoi disattivarlo con «Cerca aggiornamenti all’avvio» in **Preferenze ＞ Generali ＞ Aggiornamenti del software**.

---

## 📄 Licenza

- Uso **gratuito**, sia per privati sia per aziende, anche per lavori di grafica professionali (è consentita l’installazione sui computer aziendali).
- Per i dettagli, consulta la [LICENSE](../LICENSE) (contratto di licenza; fa fede il testo giapponese, quello inglese è una traduzione di riferimento). Le licenze del software di terze parti utilizzato sono disponibili nell’app, in **Preferenze ＞ Generali ＞ Licenza**.

## 💬 Segnalazione di bug e contatti

Usa gli [Issues](https://github.com/yunatype/yunatype/issues) di questo repository GitHub. Quando segnali un bug, indica la versione di Yunatype, la versione del sistema operativo (Windows / macOS) e i passaggi per riprodurlo.

---

> Questa traduzione è stata realizzata con l’aiuto dell’IA. Fa fede la [versione giapponese](../README.md).

Adobe, Photoshop e Illustrator sono marchi o marchi registrati di Adobe Inc.; Figma di Figma, Inc.; Windows di Microsoft Corporation; e macOS di Apple Inc. Affinity e gli altri nomi di prodotti sono marchi o marchi registrati dei rispettivi proprietari. Yunatype non è affiliato a queste aziende né da esse approvato.

Copyright (c) 2026 yunatype. All rights reserved.
