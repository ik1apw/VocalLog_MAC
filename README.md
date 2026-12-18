## 🍎 Download e Avvio su macOS / Download & First Launch on macOS

### 🇮🇹 Italiano
Nella pagina **Releases** sono disponibili due versioni compilate per macOS (compatibili a partire da **macOS 12 Monterey**):
* **Apple Silicon (`ARM64`):** per Mac con chip **M1, M2, M3, M4** e successivi.
* **Intel (`x86_64`):** per Mac meno recenti basati su processore **Intel**.

*(Per verificare quale chip monta il tuo Mac, apri il menu **Mela () → Informazioni su questo Mac**).*

**Nota per il primo avvio (Gatekeeper):**
Trattandosi di software open-source non firmato con certificato Apple Developer, al primo avvio macOS potrebbe bloccare l'apertura:
1. Fai **Control + Clic** (oppure clic con il tasto destro) sull'icona dell'applicazione nel Finder e scegli **Apri**, poi conferma cliccando nuovamente su **Apri**.
2. In alternativa, da **Terminale**, esegui: `xattr -cr NomeApplicazione.app`

---

### 🇬🇧 English
Two pre-compiled macOS builds are available on the **Releases** page (compatible with **macOS 12 Monterey** and later):
* **Apple Silicon (`ARM64`):** for Macs equipped with **M1, M2, M3, M4** or newer chips.
* **Intel (`x86_64`):** for older **Intel-based** Macs.

*(To check which processor your Mac has, open the **Apple menu () → About This Mac**).*

**First Launch Note (macOS Gatekeeper):**
Because this is open-source software not signed with a paid Apple Developer certificate, macOS may block it the first time you open it:
1. **Control + Click** (or right-click) the app icon in Finder, select **Open**, and click **Open** again in the confirmation dialog.
2. Alternatively, run this command in **Terminal**: `xattr -cr AppName.app`
VOCALLOG (macOS Silicon Edition) - MANUALE D'USO / USER MANUAL
================================================================================
Autore / Author: Emanuele - IK1APW / KE2IAU
================================================================================

### 🇮🇹 Italiano

1. PRESENTAZIONE
 
VocalLog per macOS è un logbook completo per radioamatori progettato per 
l'accessibilità totale tramite sintesi vocale nativa di macOS e navigazione 
rapida da tastiera, con supporto diretto ai database Microsoft Access (.mdb), 
esportazione/importazione ADIF (.adi) e Cabrillo (.cbr), calcolo statistico 
DXCC/Zone/Bande e ricerca automatica su QRZ.com.

3. REQUISITI E PRIMO AVVIO SU MAC
- Sistema operativo: macOS (Apple Silicon / Intel).
- Il programma usa il motore vocale nativo di macOS ("say") e l'utility 
  "mdbtools" (già integrata nel pacchetto .app standalone) per leggere e 
  scrivere i file .mdb senza bisogno di Microsoft Access.
- Al primo avvio, se nessun database è aperto, premi Command+O per aprire un 
  file .mdb esistente oppure Command+N per creare un nuovo log vuoto.

3. TEMI VISIVI, CONTRASTO E DIMENSIONE CARATTERI (Scheda F4)
Per adattarsi a ogni esigenza visiva o condizione di luce nello shack, nella 
scheda "Lingua, Voce & QRZ" (F4) sono disponibili tre impostazioni immediate:
- Dimensione Caratteri: Normale (100%), Grande (130%), Extra Grande (160%).
- Tema Colori / Contrasto:
  * Chiaro (Standard): sfondo chiaro con testo nero ad alta leggibilità.
  * Scuro (Dark Mode): sfondo scuro riposante per operatività notturna.
  * Alto Contrasto (Giallo su Nero): massimo contrasto per ipovedenti.
- Lingua Interfaccia: Italiano (IT) o English (EN), con cambio automatico 
  della voce di sintesi.

4. SCORCIATOIE DA TASTIERA PRINCIPALI
- F1: Vai alla scheda Ricerca, Modifica ed Elimina QSO.
- F2: Vai alla scheda Nuovo QSO (imposta automaticamente ora GMT attuale).
- F3: Controllo Rapido Nominativo (verifica istantanea se già collegato).
- F4: Vai alla scheda Lingua, Voce, Temi e Credenziali QRZ.com.
- F5: Cerca automaticamente Nome, Città, Paese e Locatore su QRZ.com.
- Command+S: Salva il nuovo QSO (o salva le modifiche nella finestra Edit).
- Command+T: Aggiorna Data e Ora GMT correnti.
- Command+O: Apri un logbook (.mdb).
- Command+N: Crea un nuovo logbook vuoto (.mdb).
- Command+M: Attiva / Disattiva la sintesi vocale.
- ESC: Interrompe immediatamente la lettura vocale in corso.
- Option + Freccia Sinistra / Destra (oppure Ctrl + Frecce): Spelling 
  carattere per carattere all'interno di qualsiasi campo di testo.

5. IMPORTAZIONE, ESPORTAZIONE E STATISTICHE
- Menu File -> Importa da ADIF (.adi): importa collegamenti da altri log 
  saltando automaticamente eventuali duplicati.
- Menu File -> Esporta in ADIF (.adi) / Cabrillo (.cbr): genera i file per 
  LoTW, eQSL, ClubLog o contest internazionali.
- Statistiche & Diplomi: calcola automaticamente il totale QSO, paesi DXCC 
  collegati e progressione per bande e modi.
- Backup automatico: ad ogni apertura di un database viene creata una copia 
  di sicurezza nella sottocartella "Backup_Log".

--------------------------------------------------------------------------------

### 🇬🇧 English

1. OVERVIEW

VocalLog  for macOS is a full-featured amateur radio logbook engineered 
for complete accessibility via native macOS speech synthesis and fast 
keyboard navigation, featuring direct Microsoft Access (.mdb) read/write 
support, ADIF (.adi) and Cabrillo (.cbr) import/export, DXCC/Award statistics, 
and automatic QRZ.com XML lookup.

3. REQUIREMENTS & FIRST LAUNCH ON MAC
- OS: macOS (Apple Silicon / Intel).
- Uses native macOS speech synthesis ("say") and bundled "mdbtools" utilities 
  to read and write .mdb files natively without Microsoft Access.
- On first launch, press Command+O to open an existing .mdb database or 
  Command+N to create a new empty logbook.

3. VISUAL THEMES, CONTRAST & FONT SCALING (F4 Tab)
In the "Language, Voice & QRZ" tab (F4), you can customize the interface:
- Font Size: Normal (100%), Large (130%), Extra Large (160%).
- Color Theme / Contrast:
  * Light (Standard): bright background with crisp black text.
  * Dark Mode: dark background ideal for low-light shack operation.
  * High Contrast (Yellow on Black): maximum visibility contrast.
- Interface Language: Italiano (IT) or English (EN), automatically switching 
  the speech synthesis voice to match the selected language.

4. KEYBOARD SHORTCUTS
- F1: Switch to Search, Edit & Delete QSOs tab.
- F2: Switch to New QSO tab (automatically refreshes current GMT time).
- F3: Quick Callsign Check (instant worked-before check).
- F4: Switch to Language, Voice, Themes & QRZ.com settings tab.
- F5: Lookup Name, QTH, Country and Grid Locator on QRZ.com.
- Command+S: Save current QSO (or save edits in the Edit window).
- Command+T: Refresh current Date and GMT Time.
- Command+O: Open an existing logbook (.mdb).
- Command+N: Create a new empty logbook (.mdb).
- Command+M: Toggle speech synthesis On / Off.
- ESC: Immediately stop current speech output.
- Option + Left / Right Arrow (or Ctrl + Arrows): Character-by-character 
  phonetic/letter spelling inside any text input field.

5. IMPORT, EXPORT & AUTOMATIC BACKUP
- File Menu -> Import from ADIF (.adi): imports external logs while skipping 
  duplicates.
- File Menu -> Export to ADIF (.adi) / Cabrillo (.cbr): generates standard 
  files for LoTW, eQSL, or contest submissions.
- Automatic Backup: every time a database is opened, a timestamped backup 
  copy is automatically saved inside the "Backup_Log" folder.
  
======================================================================
