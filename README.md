# ⚽ Prenotazione Partite · 5v5 → 8v8 (`v1.1`)

Web App / PWA per gestire in tempo reale convocazioni dinamiche (da **5 vs 5** fino a **8 vs 8** con gestione automatica delle riserve), album figurine del gruppo, sorteggio squadre bilanciato per ruoli e livello, e archivio storico delle partite.

🔗 **App Live:** [https://cage990.github.io/Prenotazione-Partite/](https://cage990.github.io/Prenotazione-Partite/)

---

## ✨ Funzionalità Principali

* **Convocazioni Dinamiche (5v5 → 8v8):**
  * Fino a 10 iscritti: avanzamento verso il **5 vs 5**.
  * Da 10 a 16 iscritti: passaggio automatico a **5v5, 6v6, 7v7, 8v8**; se il numero è dispari, l'ultimo iscritto resta in *attesa del compagno pari*.
  * Oltre 16 iscritti: scatta la lista **Riserve** con subentro automatico in caso di defezione.
* **Album Figurine del Gruppo:**
  * Ogni giocatore crea al primo accesso la propria figurina con foto ottimizzata, numero di maglia, ruolo primario e ruoli secondari.
* **Generatore Squadre Bilanciato:**
  * Suddivide i convocati equilibrando reparti (`POR`, `DEF`, `MID`, `ATT`), ruoli specifici e valutazione tecnica (da `0.5` a `5.0` stelle, gestita dagli Admin).
  * Gestisce automaticamente i casi con 0, 1 o 2+ portieri (*portiere a giro* o adattamento del secondo portiere).
  * Permette di scaricare la **Scheda Riconoscimento AI (PNG)** con foto e numeri di maglia delle due squadre.
* **Classifica & Archivio Partite:**
  * Storico risultati con link agli highlights video, assegnazione rapida di **Gol** e **Assist** e aggiornamento automatico di presenze, vittorie e classifica marcatori.
* **Condivisione WhatsApp & PWA:**
  * Copia con un tocco di convocazioni e formazioni formattate per WhatsApp.
  * Installabile sulla schermata Home di **iPhone (Safari)** e **Android (Chrome)** con aggiornamento automatico tramite Service Worker.

---

## 🗂️ Struttura dei File

| File | Descrizione |
| :--- | :--- |
| `index.html` | Applicazione completa (interfaccia, logica dinamica, Firebase Realtime Database, generatore squadre e canvas PNG). |
| `manifest.json` | Configurazione Progressive Web App (nome, colori, modalità standalone, icone). |
| `sw.js` | Service Worker per caching veloce e notifica automatica delle nuove versioni. |
| `icon.svg` | Logo vettoriale ufficiale dell'app. |
| `icon-192.png` / `icon-512.png` | Icone raster per schermata Home iOS e Android. |

---

## 🔐 Accesso e Ruoli

* **PIN Gruppo:** consente ai giocatori di creare la propria figurina al primo accesso, prenotarsi/cancellarsi dalla partita, consultare l'Album e generare le squadre.
* **PIN Admin:** sblocca la configurazione di data/campo della partita, l'inserimento di ospiti o compagni dall'Album, la modifica delle figurine, la regolazione delle stelle e la registrazione dei risultati ufficiali.

---

## 📱 Installazione su Smartphone (Consigliata)

1. Apri [https://cage990.github.io/Prenotazione-Partite/](https://cage990.github.io/Prenotazione-Partite/) dal browser del telefono (**Safari** su iPhone, **Chrome** su Android).
2. Tocca **Condividi** (iPhone) o il menu **⋮** (Android).
3. Seleziona **Aggiungi alla schermata Home**.
