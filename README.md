# ⚽ Prenotazione Partite · 5v5 → 8v8 (`v2.0`)

Web App / PWA con interfaccia **EA FC Walkout** sincronizzata in tempo reale per gestire convocazioni dinamiche (da **5 vs 5** fino a **8 vs 8** con riserve automatiche), barra di avanzamento live, orario di adesione per ogni iscritto, album figurine a fasce dinamiche (Speciale, Oro, Argento, Bronzo) con calcolo automatico di Overall e stelle, PIN personale per ogni scheda, sorteggio squadre bilanciato, registro attività Admin e archivio storico delle partite.

🔗 **Apri l'app live:** [https://cage990.github.io/Prenotazione-Partite/](https://cage990.github.io/Prenotazione-Partite/)  
📋 **Storico versioni e novità:** [Consulta il Changelog](./changelog.md)

---

## ✨ Funzionalità principali

* **Design EA FC Walkout & Navigazione Mobile:** Tema ossidiana ad alto contrasto con accenti ciano/oro, barra di navigazione fissa in basso per l'uso a una mano e indicatore progressivo `10 → 12 → 14 → 16` giocatori.
* **Gestione Partita Aperta / Chiusa:** Finché un Admin non crea e apre una nuova partita (`➕ Crea e Apri Nuova Partita`), i giocatori visualizzano l'avviso *"Nessuna partita in programma"* e possono consultare esclusivamente **Album** e **Stats**.
* **Convocazioni dinamiche (5v5 → 8v8) con data e ora di adesione:**
  * Ogni prenotazione riporta il timestamp in formato corto (`🕒 gg/mm hh:mm`).
  * **Da 1 a 9 iscritti:** conteggio verso la soglia minima di 10 giocatori per il 5 vs 5.
  * **Da 10 a 16 iscritti:** formato automatico pari (`5 vs 5`, `6 vs 6`, `7 vs 7`, `8 vs 8`), con slot di attesa per il giocatore dispari.
  * **Oltre 16 iscritti:** tetto massimo `8 vs 8` raggiunto; dal 17° iscritto scatta la **lista riserve** con subentro automatico in caso di rinuncia.
* **Album Figurine Walkout & Autonomia Foto/PIN:**
  * Ogni giocatore crea la propria figurina al primo accesso scegliendo foto primo piano, numero di maglia, PIN personale, ruolo primario, ruoli secondari e i **6 parametri abilità (`40 – 99`)** stile FC (`VEL, TIR, PAS, DRI, DIF, FIS` oppure i parametri specifici per portieri `POR`).
  * L'app calcola in automatico l'**Overall (`OVR`)**, la fascia grafica della card (**Speciale 85+**, **Oro 75–84**, **Argento 65–74**, **Bronzo <65**) e le **Stelle (`0.5` → `5.0`)**.
  * Tramite il tasto **`📷 Foto / PIN`**, ogni giocatore aggiorna in autonomia la propria foto e il proprio PIN; gli Admin possono modificare o eliminare (`🗑️ Elimina Figurina`) qualsiasi scheda.
* **Generatore Squadre Bilanciate (solo Admin):** Algoritmo di sorteggio esclusivo per gli Admin che bilancia reparti (`POR`, `DEF`, `MID`, `ATT`), ruoli secondari e stelle, gestendo automaticamente il **portiere a giro** se mancano portieri in lista.
* **Registro Log Attività (solo Admin):** Scheda **`📋 Log`** visibile solo agli Admin con cronologia filtrabile di prenotazioni, disdette, modifiche alle figurine, apertura/chiusura partite, generazione squadre e risultati salvati.
* **Scheda Riconoscimento AI & WhatsApp:** Copia con un tap delle convocazioni o delle formazioni formattate per WhatsApp ed esportazione immagine `PNG` con foto, ruoli e numeri di maglia.
* **Archivio Partite, Video & Classifiche:** Registrazione risultati, assegnazione rapida di gol e assist, link agli highlights video, classifica automatica di presenze, vittorie, gol e assist ed eliminazione delle partite archiviate (solo Admin) con storno automatico delle statistiche.

---

## 📁 Struttura del Repository

| File | Descrizione |
| :--- | :--- |
| `index.html` | Applicazione completa (UI EA FC Walkout, logica convocazioni, calcolatore FC, sorteggio squadre, Album, Stats, Log Admin, Firebase Auth e Realtime Database) |
| `manifest.json` | Configurazione Progressive Web App (nome, colori tema `#05070d`, modalità `standalone` e icone) |
| `sw.js` | Service Worker per cache offline e rilevamento automatico nuove versioni |
| `icon.svg` | Logo vettoriale ufficiale **Esagono Walkout 8v8** |
| `icon-192.png` | Icona PNG 192×192 per dispositivi mobili |
| `icon-512.png` | Icona PNG 512×512 ad alta risoluzione |
| `README.md` | Documentazione generale del progetto |
| `changelog.md` | Registro cronologico degli aggiornamenti e dei fix per versione |
