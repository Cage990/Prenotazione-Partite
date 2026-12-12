# 📋 Changelog — Prenotazione Partite (5v5 → 8v8)

Tutte le novità, i miglioramenti e le correzioni introdotte nelle varie versioni della Web App / PWA.

---

## [v1.5] - 2026-12-12
### 🔐 Sicurezza Profili & Autonomia Giocatori
- **PIN Personale per ogni figurina:** Ogni giocatore imposta un PIN numerico personale (4–6 cifre) alla creazione o al primo collegamento della propria scheda, proteggendo l'accesso al profilo da nuovi dispositivi o dopo lo svuotamento della cache. Gli Admin possono visualizzare, modificare o reimpostare il PIN di qualsiasi giocatore dal pannello `✏️ Modifica`.
- **Modifica autonoma Foto e PIN:** Aggiunto il tasto `📷 Foto / PIN` nella barra personale e sulla propria figurina nell'Album, permettendo a ogni giocatore di aggiornare o rimuovere la foto primo piano (con ritaglio quadrato e compressione automatica) e modificare il proprio PIN in autonomia.

### ⚡ Valutazione Stile EA FC & Gestione Archivio
- **Calcolatore Abilità stile FC:** Introdotto il secondo passaggio guidato nella creazione e modifica delle figurine con 6 parametri numerici su scala `40 – 99` (`VEL, TIR, PAS, DRI, DIF, FIS` per i giocatori di movimento; `TUFF, PRESA, RINV, RIFL, VEL, PIAZ` per i portieri `POR`). L'app calcola in tempo reale l'**Overall (`OVR`)** pesato sul ruolo principale e assegna automaticamente le **Stelle (`0.5` → `5.0`)**, lasciando agli Admin la possibilità di ritoccare singoli parametri o stelle.
- **Eliminazione partite archiviate (solo Admin):** Aggiunto il pulsante `🗑️ Elimina` sulle partite salvate nell'archivio storico (`📊 Stats`), con storno automatico di presenze, vittorie, gol e assist collegati dalla classifica.

---

## [v1.4] - 2026-12-12
### 🔐 Sicurezza & Autenticazione Database
- **Autenticazione Anonima Silenziosa:** Integrato `Firebase Authentication` (`signInAnonymously`) al momento dell'accesso tramite PIN, mantenendo l'ingresso immediato per i giocatori senza richiedere registrazioni o account esterni.
- **Regole Database Protette (`auth != null`):** Aggiornate le regole di sicurezza di Firebase Realtime Database per richiedere una sessione autenticata su tutti i nodi (`match`, `players`, `history`, `logs`), rimuovendo la scadenza temporale della modalità test.

---

## [v1.3] - 2026-12-01
### ✨ Novità & Tracciabilità
- **Data e ora di adesione nell'elenco prenotati:** Accanto a ciascun giocatore iscritto (titolari, giocatore in attesa del pari e riserve) viene mostrato il badge con data e ora esatta di prenotazione in formato corto (`🕒 gg/mm hh:mm`), rendendo verificabile l'ordine cronologico di arrivo.
- **Registro Log Attività (solo Admin):** Aggiunta la quarta scheda **`📋 Log`** riservata esclusivamente agli Admin, con sincronizzazione in tempo reale di tutte le operazioni eseguite dal gruppo (prenotazioni, disdette, rimozioni, apertura/chiusura partite, creazione o modifica figurine, regolazione stelle, generazione squadre e risultati salvati), completa di filtri per categoria e conservazione automatica degli ultimi 150 eventi.

---

## [v1.2] - 2026-12-01
### 🔧 Fix & Miglioramenti post-test
- **Stelle sempre visibili nell'Album:** Tutti i giocatori possono visualizzare la valutazione a stelle (`0.5` → `5.0`) e il punteggio numerico su ogni figurina nell'Album. La possibilità di modificare stelle, ruoli, numero di maglia o statistiche resta riservata esclusivamente agli **Admin** tramite il tasto `✏️ Modifica`.
- **Generazione Squadre riservata agli Admin:** Il pulsante `👕 Genera Squadre` è visibile e cliccabile solo per gli Admin; per gli utenti standard viene nascosto e il tasto `📋 Copia WhatsApp` si adatta a tutta larghezza.
- **Gestione stato Partita (Aperta / Chiusa):** Finché un Admin non crea e apre una partita (`➕ Crea e Apri Nuova Partita` o `⚙️ Partita`), gli utenti normali visualizzano l'avviso *"Nessuna partita in programma"* senza poter effettuare prenotazioni e possono consultare esclusivamente le sezioni **Album** e **Stats**.
- **Chiusura automatica e manuale delle convocazioni:** Aggiunto il pulsante `🔒 Chiudi Partita` nelle impostazioni Admin e l'opzione per chiudere automaticamente le prenotazioni al salvataggio del risultato a fine gara.

---

## [v1.1] - 2026-11-30
### ✨ Novità & PWA
- **Installazione su smartphone (PWA):** Aggiunti `manifest.json` e Service Worker (`sw.js`) con supporto all'installazione su schermata Home per iOS (Safari) e Android (Chrome) e banner di aggiornamento automatico in-app.
- **Identità visiva e icone ufficiali:** Introdotto lo scudetto vettoriale (`icon.svg`), le icone PNG (`icon-192.png` e `icon-512.png`) e il generatore PNG integrato nel pannello Admin.
- **Indicatore versione:** Aggiunto il badge versione accanto al titolo principale dell'app.

---

## [v1.0] - 2026-11-29
### 🚀 Rilascio Iniziale
- **Convocazioni dinamiche (5v5 → 8v8):** Gestione automatica dei titolari (minimo 10, massimo 16), slot di attesa per il giocatore dispari e lista riserve con subentro automatico in caso di rinuncia.
- **Album Figurine & Live Sync:** Sincronizzazione in tempo reale tramite Firebase Realtime Database con profili giocatore, numero di maglia, ruolo primario, ruoli secondari e foto primo piano compressa.
- **Bilanciamento Squadre & Condivisione:** Algoritmo di sorteggio equilibrato per reparti, ruoli secondari e stelle, gestione automatica del portiere a giro, esportazione scheda riconoscimento AI (`PNG`), messaggi formattati per WhatsApp e archivio storico partite con classifica marcatori/assist.
