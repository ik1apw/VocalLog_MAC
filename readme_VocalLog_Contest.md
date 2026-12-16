================================================================================
VOCALLOG CONTEST VHF/UHF/SHF CAT (macOS Edition) - MANUALE D'USO / USER MANUAL
================================================================================
Autore / Author: Emanuele - IK1APW / KE2IAU
GitHub: https://github.com/ik1apw
================================================================================

[ITALIANO]

1. PRESENTAZIONE
VocalLog Contest VHF/UHF/SHF CAT per macOS è un software dedicato ai contest 
VHF, UHF e Microonde (da 50 MHz fino a 24 GHz), progettato per operare 
senza distrazioni visive grazie alla sintesi vocale nativa di macOS, al 
controllo radio CAT integrato, al calcolo automatico delle distanze QRB in km 
e all'esportazione conforme allo standard europeo REG1TEST (.edi).

2. CONFIGURAZIONE CONTEST E LOCATORE (Scheda Contest & Export EDI)
Prima di iniziare il contest:
- Apri la scheda "Contest & Export EDI" e inserisci il tuo Nominativo e il tuo 
  Locatore Maidenhead a 6 caratteri (es. JN44AA), indispensabile per il 
  calcolo automatico dei chilometri (QRB) e del punteggio ODX.
- Compila i dati della stazione (Categoria, Potenza, Antenna, Apparato) e 
  premi "Salva Dati Contest".

3. CONTROLLO RADIO CAT INTEGRATO (Scheda F4)
Nella scheda "Lingua, Voce, QRZ & CAT" (F4) puoi collegare direttamente il 
ricetrasmettitore tramite cavo USB senza software esterni:
- Seriale Diretta - Icom CI-V: seleziona la porta /dev/cu.*, il baud rate 
  (es. 115200) e l'indirizzo esadecimale CI-V della radio (es. 98 per IC-7610, 
  94 per IC-7300, A2 per IC-9700, A4 per IC-705).
- Seriale Diretta - Yaesu / Kenwood: seleziona la porta USB e il baud rate.
- Hamlib TCP (rigctld): connessione di rete su 127.0.0.1 porta 4532.
- Offset Transverter (+MHz): inserisci l'offset (es. 116 per transverter 
  144 MHz su base 28 MHz, oppure 10340 per 10 GHz) per leggere e salvare 
  direttamente la frequenza reale in banda.
- Il programma aggiorna automaticamente banda, frequenza, modo e RST (59 o 
  599) ogni volta che muovi il VFO o cambi banda sulla radio.

4. ACCESSIBILITÀ, TEMI VISIVI E CARATTERI (Scheda F4)
- Dimensione Caratteri: Normale (100%), Grande (130%), Extra Grande (160%).
- Tema Colori / Contrasto:
  * Chiaro (Standard): sfondo chiaro con testo nero.
  * Scuro (Dark Mode): tema scuro per sessioni notturne.
  * Alto Contrasto (Giallo su Nero): massima leggibilità ad alto contrasto.
- Lingua: Italiano (IT) / English (EN) con selezione automatica della voce.

5. SCORCIATOIE DA TASTIERA IN CONTEST
- F1: Vai al Log Contest (cerca, ascolta, modifica con Invio o elimina con Canc).
- F2: Vai a Nuovo QSO (posiziona il cursore sul Nominativo).
- F3: Controllo Rapido Duplicati sulla banda attiva.
- F4: Vai a Impostazioni Lingua, Voce, Temi, QRZ e CAT Radio.
- F5: Cerca Nome e Locatore del corrispondente su QRZ.com.
- F6: Annuncia vocalmente Banda, Frequenza (in MHz) e Modo letti dal CAT.
- Command+S: Salva il QSO contest e incrementa il progressivo (STX).
- Command+T: Aggiorna l'ora GMT attuale.
- Command+E: Esporta il log della banda selezionata in formato REG1TEST (.edi).
- Command+I: Importa QSO da un file ADIF (.adi).
- Command+O / Command+N: Apri un log contest (.db) o creane uno nuovo.
- Command+M: Attiva / Disattiva la voce.
- ESC: Ferma immediatamente la sintesi vocale.
- Option + Freccia Sinistra / Destra: Lettura carattere per carattere.

--------------------------------------------------------------------------------

[ENGLISH]

1. OVERVIEW
VocalLog Contest VHF/UHF/SHF CAT for macOS is a dedicated contest logger for 
VHF, UHF, and Microwave bands (50 MHz through 24 GHz), built for eyes-free 
and accessible operation using native macOS speech synthesis, built-in CAT 
rig control, automatic Maidenhead QRB distance calculation in kilometers, and 
IARU Region 1 REG1TEST (.edi) export.

2. CONTEST & LOCATOR SETUP (Contest & EDI Export Tab)
Before operating:
- Open the "Contest & EDI Export" tab and enter your Callsign and your 
  6-character Maidenhead Grid Locator (e.g., JN44AA), required for automatic 
  QRB kilometer scoring and ODX tracking.
- Fill in your station details (Section, TX Power, Antenna, Rig) and click 
  "Save Contest Info".

3. BUILT-IN CAT RIG CONTROL (F4 Tab)
In the "Language, Voice, QRZ & CAT" tab (F4), connect your transceiver directly 
via USB without external middleware:
- Direct Serial - Icom CI-V: choose the /dev/cu.* port, baud rate (e.g., 115200), 
  and hexadecimal CI-V address (e.g., 98 for IC-7610, 94 for IC-7300, A2 for 
  IC-9700, A4 for IC-705).
- Direct Serial - Yaesu / Kenwood: select the USB port and baud rate.
- Hamlib TCP (rigctld): connect via network to 127.0.0.1 port 4532.
- Transverter Offset (+MHz): enter your transverter offset (e.g., 116 for 
  144 MHz on a 28 MHz IF, or 10340 for 10 GHz) to log true on-air frequencies.
- Band, frequency, mode, and default RST (59 or 599) update automatically as 
  you tune or switch bands on the radio.

4. ACCESSIBILITY, VISUAL THEMES & FONT SCALING (F4 Tab)
- Font Size: Normal (100%), Large (130%), Extra Large (160%).
- Color Theme / Contrast:
  * Light (Standard): bright background with black text.
  * Dark Mode: dark theme for low-light operating.
  * High Contrast (Yellow on Black): maximum contrast for low-vision users.
- Language: Italiano (IT) or English (EN) with automatic voice switching.

5. CONTEST KEYBOARD SHORTCUTS
- F1: Switch to Contest Log (search, listen, edit with Enter, delete with Del).
- F2: Switch to New QSO (focuses Callsign entry).
- F3: Quick Duplicate Check on the active band.
- F4: Switch to Language, Voice, Themes, QRZ & Radio CAT settings.
- F5: Lookup correspondent Name and Grid Locator on QRZ.com.
- F6: Speak current Band, Frequency (MHz), and Mode read from CAT.
- Command+S: Save contest QSO and auto-increment sent serial (STX).
- Command+T: Refresh current GMT time.
- Command+E: Export the active band log to REG1TEST (.edi) format.
- Command+I: Import QSOs from an ADIF (.adi) file.
- Command+O / Command+N: Open an existing contest log (.db) or create a new one.
- Command+M: Toggle speech synthesis On / Off.
- ESC: Immediately stop speech output.
- Option + Left / Right Arrow: Character-by-character spelling in text fields.
================================================================================