    # VocalLog Mac @ IK1APW Emanuele

**Accessible Ham Radio Station Log for macOS Silicon with Built-in Speech Synthesis (IT / EN)**  
**Log di Stazione Radioamatoriale Accessibile per macOS Silicon con Sintesi Vocale Integrata (IT / EN)**

[English](#-english) | [Italiano](#-italiano)

---

## 🇬🇧 English

**VocalLog Mac** is a lightweight, keyboard-driven amateur radio logging software for macOS designed specifically for blind and visually impaired operators (OM/YL), as well as anyone looking for a fast, voice-assisted station log.

It works natively with zero-configuration **SQLite (`.db`)** databases—requiring no external database drivers—and integrates macOS's native speech synthesis (`say`) so it works out-of-the-box with system voices, instant speech interruption, and full VoiceOver compatibility.

### ✨ Key Features
* **Bilingual Interface & Auto-Voice Switch (IT / EN):** Automatically detects your macOS language on first launch and switches both the UI and the native macOS speech voice between Italian and English on the fly (`F4`).
* **100% Keyboard Accessible:** Full navigation via `Tab`, `Shift+Tab`, arrow keys, and standard macOS menu shortcuts (`Cmd` or `Ctrl`).
* **Character-by-Character Spelling (`Ctrl + Left/Right`):** Inside any text field, spells out characters, uppercase letters, numbers, and punctuation one by one—ideal for verifying callsigns and frequencies.
* **Real-Time Duplicate Check & Voice Summary:** Automatically checks your log as soon as you leave the callsign field and announces whether it's a new callsign or how many times you've worked them before (with last QSO date, frequency, and mode).
* **QRZ.com XML Lookup (`F5`):** Fetches operator name and QTH directly from QRZ.com, fills in the fields, and reads them aloud.
* **Search, Edit & Delete (`F1`):** Browse recent QSOs or search by callsign, QTH, or award/notes. Press `Enter` on any result to edit fields or `Backspace` / `Delete` to remove erroneous entries.
* **Awards, Contests & Windows Migration (`Cmd + E` / `Cmd + I`):** Filter QSOs by award/notes and export to **ADIF (`.adi`)** or **Cabrillo (`.cbr`)**. Import from ADIF (including logs exported from **VocalLog MDB** on Windows) or merge another `.db` log with automatic duplicate skipping.
* **Automatic Backups:** Creates a timestamped backup copy in the `Backup_Log` subfolder every time you open a database.

### ⌨️ Keyboard Shortcuts
*(Note: Both `Command (⌘)` and `Control` work for main shortcuts).*

| Shortcut | Action |
| :--- | :--- |
| `Cmd + N` | Create a new empty station log database (`.db`) |
| `Cmd + O` | Open an existing station database (`.db`) |
| `F2` | Switch to **New QSO** tab |
| `F5` | Lookup current callsign on **QRZ.com** (Name & QTH) |
| `Cmd + T` | Update UTC (GMT) date and time to current clock |
| `Cmd + S` | Save QSO (or save changes in Edit window) |
| `F3` | Open **Quick Callsign Check** dialog |
| `F1` | Switch to **Search & Edit** tab (`Enter` to edit, `Backspace`/`Del` to delete) |
| `Cmd + E` / `Cmd + I` | Switch to **Import & Export** tab (ADIF / Cabrillo) |
| `F4` | Switch to **Language, Voice & QRZ** settings |
| `Cmd + M` | Mute / Unmute built-in speech synthesis |
| `Ctrl + Left / Right` | Spell text character by character inside any input box |
| `ESC` | Immediately stop ongoing speech (or close modal dialogs) |

### 🚀 Getting Started (macOS App)
1. Download `VocalLog_Mac.zip` from the [Releases](../../releases) page and unzip it.
2. Move **`VocalLog_Mac.app`** into your **Applications** folder.
3. **First Launch (macOS Gatekeeper):** Since the app is open-source and not signed with a paid Apple Developer certificate, macOS may show an *"Unidentified Developer"* warning the first time you open it:
   * Right-click (or `Ctrl + Click`) on `VocalLog_Mac.app` and select **Open**, then confirm **Open** in the dialog (only needed once).
   * Alternatively, open Terminal and run: `xattr -cr /Applications/VocalLog_Mac.app`
4. **Full Keyboard Navigation Tip:** On macOS, press **`Ctrl + F7`** (or enable *Keyboard Navigation* in *System Settings > Keyboard*) so the `Tab` key cycles through all buttons and checkboxes as well as text fields.
5. Press **`Cmd + N`** to create a new empty `.db` log, or **`Cmd + O`** to open an existing one.

---

## 🇮🇹 Italiano

**VocalLog Mac** è un programma leggero e interamente navigabile da tastiera per la gestione del log di stazione radioamatoriale su macOS, progettato per operatori non vedenti e ipovedenti (OM/YL) e per chiunque desideri un log rapido con supporto vocale integrato.

Utilizza nativamente database **SQLite (`.db`)** — senza richiedere driver esterni — e integra la sintesi vocale nativa di macOS (`say`) per funzionare subito con le voci di sistema, l'interruzione istantanea del parlato e la piena compatibilità con VoiceOver.

### ✨ Caratteristiche Principali
* **Interfaccia Bilingue e Cambio Voce Automatico (IT / EN):** Rileva automaticamente la lingua di macOS al primo avvio e permette di passare istantaneamente dall'Italiano all'Inglese (`F4`), aggiornando anche la voce di sintesi.
* **100% Accessibile da Tastiera:** Navigazione completa tramite `Tab`, `Shift+Tab`, frecce direzionali e scorciatoie da tastiera (`Cmd` o `Ctrl`).
* **Lettura Carattere per Carattere (`Ctrl + Freccia Sinistra/Destra`):** All'interno di qualsiasi casella di testo legge una lettera o un simbolo alla volta (segnalando maiuscole, numeri e punteggiatura), ideale per controllare nominativi e frequenze.
* **Controllo Duplicati in Tempo Reale:** Appena esci dal campo Nominativo verifica automaticamente nello storico se è un nuovo nominativo o quante volte lo hai già collegato (indicando data, frequenza e modo dell'ultimo QSO).
* **Ricerca su QRZ.com (`F5`):** Recupera automaticamente Nome operatore e QTH da QRZ.com, compila i campi e li legge ad alta voce.
* **Ricerca, Modifica ed Eliminazione (`F1`):** Consulta gli ultimi QSO o cerca per nominativo, QTH o diploma/note. Premi `Invio` su un risultato per modificarlo oppure `Backspace` / `Canc` per eliminarlo.
* **Gestione Diplomi, Contest e Migrazione da Windows (`Cmd + E` / `Cmd + I`):** Filtra i QSO per nome del diploma/note ed esporta in formato **ADIF (`.adi`)** o **Cabrillo (`.cbr`)**. Importa file ADIF (inclusi i log esportati da **VocalLog MDB** su Windows) o unisce altri database `.db` evitando automaticamente i doppioni.
* **Backup Automatico:** Ad ogni apertura crea una copia di sicurezza datata nella sottocartella `Backup_Log`.

### ⌨️ Scorciatoie da Tastiera
*(Nota: per i comandi principali funzionano sia `Command (⌘)` che `Control`).*

| Tasto / Combinazione | Funzione |
| :--- | :--- |
| `Cmd + N` | Crea un nuovo database log vuoto (`.db`) |
| `Cmd + O` | Apri un database log esistente (`.db`) |
| `F2` | Vai alla scheda **Nuovo QSO** |
| `F5` | Cerca il nominativo su **QRZ.com** (Nome e QTH) |
| `Cmd + T` | Aggiorna data e ora UTC (GMT) all'istante |
| `Cmd + S` | Salva il QSO (o le modifiche nella finestra di modifica) |
| `F3` | Apri il **Controllo Rapido Nominativo** |
| `F1` | Vai alla scheda **Cerca e Modifica** (`Invio` modifica, `Backspace`/`Canc` elimina) |
| `Cmd + E` / `Cmd + I` | Vai alla scheda **Importa ed Esporta** (ADIF / Cabrillo) |
| `F4` | Vai alle impostazioni **Lingua, Voce e QRZ.com** |
| `Cmd + M` | Attiva / Disattiva (Muto) la sintesi vocale integrata |
| `Ctrl + Freccia Sx / Dx` | Legge il testo lettera per lettera dentro qualsiasi casella |
| `ESC` | Ferma immediatamente la voce mentre parla (o chiude le finestre) |

### 🚀 Avvio Rapido (Applicazione macOS)
1. Scarica `VocalLog_Mac.zip` dalla sezione [Releases](../../releases) ed estrai il file.
2. Trascina **`VocalLog_Mac.app`** nella cartella **Applicazioni** del Mac.
3. **Primo Avvio (Sicurezza Gatekeeper di macOS):** Trattandosi di software open-source non firmato con un certificato a pagamento Apple Developer, al primo avvio macOS potrebbe mostrare l'avviso *"Sviluppatore non identificato"*:
   * Fai clic destro (oppure `Ctrl + Clic`) su `VocalLog_Mac.app`, seleziona **Apri** e conferma cliccando nuovamente su **Apri** (operazione richiesta solo la prima volta).
   * In alternativa, apri il Terminale ed esegui: `xattr -cr /Applications/VocalLog_Mac.app`
4. **Suggerimento per Navigazione Completa da Tastiera:** Su macOS premi **`Ctrl + F7`** (oppure attiva *Navigazione da tastiera* in *Impostazioni di Sistema > Tastiera*) affinché il tasto `Tab` raggiunga anche tutti i pulsanti e le caselle di spunta oltre ai campi di testo.
5. Premi **`Cmd + N`** per creare un nuovo log `.db` vuoto, oppure **`Cmd + O`** per aprirne uno esistente.

---

**73 & Good DX!**
    

