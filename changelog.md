# 📋 Changelog — Prenotazione Partite (5v5 → 8v8)

Tutte le novità, i miglioramenti e le correzioni introdotte nelle varie versioni della Web App / PWA.

---

## [v2.1] - 2026-12-18
### 🎬 Highlights, Tabellino & Scaletta YouTube
- **Modale Revisione Highlights:** Aggiunto accesso dall'Archivio Partite (`🎬 Revisiona Highlights & Scaletta`) con player YouTube embed e salto diretto al secondo dell'evento.
- **Import JSON eventi:** Importazione di file `partita_*_eventi.json` sul nodo Firebase Realtime Database `highlights/{matchId}` (riservata agli Admin).
- **Conferma idempotente:** Assegnazione di tipo (`gol`, `parata`, `palo`, `occasione`), squadra e giocatore con aggiornamento/storno sicuro dei gol in `players/{id}/stats`.
- **Export scaletta YouTube:** Copia rapida e download `.txt` dei capitoli generati dagli eventi confermati (con filtro anti-duplicati sotto i 10 secondi).
- **Cache PWA:** Aggiornato `CACHE_NAME` in `sw.js` a `partite-8v8-v2.1` per il banner di aggiornamento.

---

## [v2.0] - 2026-12-12
### 🎨 Restyling EA FC Walkout & Nuovo Logo Esagono 8v8
- **Nuova interfaccia EA FC Walkout:** Ridisegnata l'intera grafica con palette ossidiana, bagliori ciano/oro, card traslucide, tipografia sportiva condensata (`Barlow Condensed`), barra segmentata di avanzamento convocazioni (`10` → `12` → `14` → `16`) e barra di navigazione fissa in basso per l'uso a una mano su smartphone.
- **Album Figurine a 4 fasce dinamiche:** Le carte nell'Album cambiano automaticamente stile in base all'Overall calcolato: **Speciale Walkout (`85+`)**, **Oro Raro (`75–84`)**, **Argento (`65–74`)** e **Bronzo (`< 65`)**.
- **Nuovo Logo Esagono Walkout 8v8:** Aggiornati `icon.svg` e il generatore PNG interno (`icon-192.png` e `icon-512.png`) con il nuovo scudetto esagonale ciano/oro.

### 🛡️ Gestione Admin
- **Eliminazione Figurina (`🗑️ Elimina Figurina`):** Aggiunto nel pannello Admin `✏️ Modifica` il pulsante per eliminare definitivamente una figurina dall'Album (rimuovendo anche l'eventuale prenotazione attiva e registrando l'evento nel Log).

---

## [v1.5] - 2026-12-12
### 🔐 Sicurezza Profili & Autonomia Giocatori
- **PIN Personale per ogni figurina:** Ogni giocatore imposta un PIN numerico personale (4–6 cifre) alla creazione o al primo collegamento della propria scheda, proteggendo l'accesso al profilo da nuovi dispositivi o dopo lo svuotamento della cache. Gli Admin possono visualizzare, modificare o reimpostare il PIN di qualsiasi giocatore dal pannello `✏️ Modifica`.
- **Modifica autonoma Foto e PIN:** Aggiunto il tasto `📷 Foto / PIN` nella barra personale e sulla propria figurina nell'Album, permettendo a ogni giocatore di aggiornare o rimuovere la foto primo piano e modificare il proprio PIN in autonomia.

### ⚡ Valutazione Stile EA FC & Gestione Archivio
- **Calcolatore Abilità stile FC:** Introdotto il secondo passaggio guidato nella creazione e modifica delle figurine con 6 parametri numerici su scala `40 – 99` (`VEL, TIR, PAS, DRI, DIF, FIS` per i giocatori di movimento; `TUFF, PRESA, RINV, RIFL, VEL, PIAZ` per i portieri `POR`). L'app calcola in tempo reale l'**Overall (`OVR`)** pesato sul ruolo principale e assegna automaticamente le **Stelle (`0.5` → `5.0`)**.
- **Eliminazione partite archiviate (solo Admin):** Aggiunto il pulsante `🗑️ Elimina` sulle partite salvate nell'archivio storico (`📊 Stats`), con storno automatico di presenze, vittorie, gol e assist collegati dalla classifica.

---

## [v1.4] - 2026-12-12
### 🔐 Sicurezza & Autenticazione Database
- **Autenticazione Anonima Silenziosa:** Integrato `Firebase Authentication` (`signInAnonymously`) al momento dell'accesso tramite PIN.
- **Regole Database Protette (`auth != null`):** Aggiornate le regole di sicurezza di Firebase Realtime Database per richiedere una sessione autenticata su tutti i nodi (`match`, `players`, `history`, `logs`).

---

## [v1.3] - 2026-12-01
### ✨ Novità & Tracciabilità
- **Data e ora di adesione nell'elenco prenotati:** Badge con data e ora esatta di prenotazione (`🕒 gg/mm hh:mm`).
- **Registro Log Attività (solo Admin):** Quarta scheda **`📋 Log`** con cronologia filtrabile degli ultimi 150 eventi.

---

## [v1.2] - 2026-12-01
### 🔧 Fix & Miglioramenti post-test
- **Stelle visibili a tutti nell'Album**, **Generazione Squadre riservata agli Admin** e **Gestione stato Partita Aperta / Chiusa**.

---

## [v1.1] - 2026-11-30
### ✨ Novità & PWA
- **Installazione su smartphone (PWA)** con `manifest.json`, `sw.js` e banner di aggiornamento automatico.

---

## [v1.0] - 2026-11-29
### 🚀 Rilascio Iniziale
- **Convocazioni dinamiche (5v5 → 8v8)**, **Album Figurine**, **Bilanciamento Squadre** e **Archivio Storico**.
