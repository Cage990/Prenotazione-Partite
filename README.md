# Prenotazione Partite · 5v5 → 8v8

Web app / PWA per gestire prenotazioni partite, album figurine stile FC, classifica, archivio risultati e revisione Highlights / Scaletta capitoli YouTube su Firebase Realtime Database.

## Funzionalità principali
- **Accesso e ruoli**: PIN di gruppo (`2026`) e PIN Admin (`9999`), con profilo personale protetto da PIN (4–6 cifre).
- **Album Figurine**: card con OVR, numero maglia, ruoli primario/secondario, stelle, attributi FC e contatori Presenze / Gol / Assist.
- **Partita e prenotazioni**: formato dinamico `5v5 → 8v8`, sincronizzazione live su Firebase (`match`, `players`, `history`, `highlights`, `logs`).
- **Archivio & Highlights YouTube**:
  - Incorporazione video **solo** se presente un URL/ID YouTube valido (nessun video di default).
  - Importazione JSON degli eventi (`eventi` o `events`) con gestione errori (`try/catch`), reset dell'input e controllo permessi Firebase.
  - Revisione eventi con stati `confermato` / `scartato` / `da_confermare`, salto al timestamp (`▶ Salta`), tipi predefiniti (`gol`, `autogol`, `parata`, `palo`, `occasione`) e **tipo libero (`altro`)** per voci personalizzate (es. `fallo`, `rigore`).
  - Esportazione scaletta capitoli YouTube (copia negli appunti e download `.txt`).

## Regole Firebase Realtime Database
Assicurati che il nodo `highlights` consenta lettura e scrittura agli utenti autenticati (es. `signInAnonymously`), oltre ai nodi già presenti (`match`, `players`, `history`, `logs`).

## Analisi video (workflow consigliato)
1. **Passata 1 (audio/picchi)**: individua finestre con esultanze, fischi o grida.
2. **Passata 2 (Google AI Studio a blocchi)**: estrai in JSON gli episodi ad alto impatto (`gol`, `autogol`, `palo`, `parata`, `altro`).
3. **Passata 3 (buchi)**: ricontrolla eventuali intervalli lunghi senza eventi e reimporta il JSON.
