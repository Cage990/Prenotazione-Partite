# ⚽ Prenotazione Partite · 5v5 → 8v8 (`v1.5`)

Web App / PWA sincronizzata in tempo reale per gestire convocazioni dinamiche (da **5 vs 5** fino a **8 vs 8** con riserve automatiche), orario di adesione per ogni iscritto, album figurine stile EA FC con calcolo automatico di Overall e stelle, PIN personale per ogni scheda, sorteggio squadre bilanciato, registro attività Admin e archivio storico delle partite.

🔗 **Apri l'app live:** [https://cage990.github.io/Prenotazione-Partite/](https://cage990.github.io/Prenotazione-Partite/)  
📋 **Storico versioni e novità:** [Consulta il Changelog](./changelog.md)

---

## ✨ Funzionalità principali

* **Gestione Partita Aperta / Chiusa:** Finché un Admin non crea e apre una nuova partita (`➕ Crea e Apri Nuova Partita`), i giocatori visualizzano l'avviso *"Nessuna partita in programma"* e possono consultare esclusivamente **Album** e **Stats**. Le convocazioni possono essere chiuse manualmente o automaticamente al salvataggio del risultato.
* **Convocazioni dinamiche (5v5 → 8v8) con data e ora di adesione:**
  * Ogni prenotazione riporta il timestamp in formato corto (`🕒 gg/mm hh:mm`) accanto al nome del giocatore, rendendo trasparente l'ordine di arrivo.
  * **Da 1 a 9 iscritti:** conteggio verso la soglia minima di 10 giocatori per il 5 vs 5.
  * **Da 10 a 16 iscritti:** formato automatico pari (`5 vs 5`, `6 vs 6`, `7 vs 7`, `8 vs 8`). L'eventuale giocatore dispari resta in **attesa del compagno pari** per sbloccare il formato successivo.
  * **Oltre 16 iscritti:** tetto massimo `8 vs 8` raggiunto; dal 17° iscritto scatta la **lista riserve** con subentro automatico in caso di rinuncia.
* **Album Figurine stile EA FC & Autonomia Foto/PIN:**
  * Ogni giocatore crea la propria figurina al primo accesso scegliendo foto primo piano (compressa automaticamente), numero di maglia, PIN personale, ruolo primario, ruoli secondari e i **6 parametri abilità (`40 – 99`)** stile FC (`VEL, TIR, PAS, DRI, DIF, FIS` oppure i parametri specifici per portieri `POR`).
  * L'app calcola in automatico l'**Overall (`OVR`)** pesato sul ruolo principale e le **Stelle (`0.5` → `5.0`)**, entrambi visibili nell'Album.
  * Tramite il tasto **`📷 Foto / PIN`**, ogni giocatore può aggiornare in autonomia la propria foto e il proprio PIN, mentre la modifica di ruoli, parametri FC, stelle e statistiche resta riservata agli Admin.
* **Generatore Squadre Bilanciate (solo Admin):** Algoritmo di sorteggio esclusivo per gli Admin che bilancia reparti (`POR`, `DEF`, `MID`, `ATT`), ruoli secondari e stelle, gestendo automaticamente il **portiere a giro** se mancano portieri in lista.
* **Registro Log Attività (solo Admin):** Scheda **`📋 Log`** visibile solo agli Admin che registra in tempo reale prenotazioni, disdette, modifiche alle figurine, apertura/chiusura partite, generazione squadre e risultati salvati, con filtri per categoria.
* **Scheda Riconoscimento AI & WhatsApp:** Copia con un tap delle convocazioni o delle formazioni formattate per WhatsApp ed esportazione immagine `PNG` con foto, ruoli e numeri di maglia.
* **Archivio Partite, Video & Classifiche:** Registrazione risultati, assegnazione rapida di gol e assist, link agli highlights video, classifica automatica di presenze, vittorie, gol e assist ed eliminazione delle partite archiviate (solo Admin) con storno automatico delle relative statistiche.
* **PWA installabile & Sicurezza Firebase:** Aggiungibile alla schermata Home (iOS e Android) con aggiornamenti automatici tramite Service Worker e database protetto con autenticazione anonima Firebase (`auth != null`).

---

## 📁 Struttura del Repository

| File | Descrizione |
| :--- | :--- |
| `index.html` | Applicazione completa (UI, logica convocazioni, calcolatore stile FC, sorteggio squadre, Album, Stats, Log Admin, Firebase Auth e Realtime Database) |
| `manifest.json` | Configurazione Progressive Web App (nome, colori tema, modalità `standalone` e icone) |
| `sw.js` | Service Worker per cache offline e rilevamento automatico nuove versioni |
| `icon.svg` | Logo vettoriale ufficiale dell'app |
| `icon-192.png` | Icona PNG 192×192 per dispositivi mobili |
| `icon-512.png` | Icona PNG 512×512 ad alta risoluzione |
| `README.md` | Documentazione generale del progetto |
| `changelog.md` | Registro cronologico degli aggiornamenti e dei fix per versione |

---

## 🔐 Accesso e Ruoli

* **PIN Gruppo:** sblocca l'accesso all'app e autentica la sessione su Firebase in modo trasparente.
* **PIN Personale Figurina:** codice numerico a 4–6 cifre scelto da ogni giocatore per proteggere la propria scheda quando ci si collega da un nuovo dispositivo o dopo aver svuotato la cache.
* **PIN Admin:** sblocca creazione/chiusura partite, modifica di qualsiasi figurina (inclusa lettura/reset dei PIN personali, parametri FC, stelle e statistiche), aggiunta ospiti/giocatori extra, generazione squadre, registrazione/eliminazione risultati e consultazione del **Log Attività**.

> Per personalizzare i codici generali di accesso, modifica le costanti `GROUP_PIN` e `ADMIN_PIN` nella sezione `<script type="module">` di `index.html`.
