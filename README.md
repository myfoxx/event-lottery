# Volunteers Lottery — Olympic Prize Draw System

<p align="center">
  <img src="banner.svg" alt="Volunteers Lottery — Milano Cortina 2026" width="560"/>
</p>

A single-file, offline-ready web application for running prize draws at events. Built for the **Milano Cortina 2026 Volunteers Closing Party**, open-sourced for anyone to use and adapt.

No server required. No dependencies. No install. Just open `index.html` in a browser and project it on screen.

---

## Features

- Loads participants from a CSV file (first name, last name)
- Distributes N prizes evenly across the event duration with automatic countdown
- Last 5 seconds: Olympic ring countdown (each ring = one second, with sound)
- Animated name reel during extraction
- Spotlight effect on winner reveal
- Rings intro animation between each extraction
- Confirm present / not present — if absent, re-draws immediately
- Winner log in side panel (newest on top, no scrolling needed)
- Pause / resume countdown at any time
- Export winners to `vincitori_DATE.txt` (manual button or automatic at end)
- Load previous winners file to exclude them from future sessions
- Confetti made of Olympic rings on each win
- Audio: tick during reel, ring bells during countdown, fanfare on winner
- Fully offline after first load (fonts require internet on first open)

---

## How to use

1. Put `index.html` and your `partecipanti.csv` in the same folder
2. Open `index.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. Connect your laptop to a projector
4. Fill in the setup form and load your CSV
5. Optionally load a previous winners file to exclude past winners
6. Click **AVVIA ESTRAZIONE** and walk away — it runs automatically

---

## CSV format

Two columns, comma or semicolon separated. No header row needed.

```
Mario,Rossi
Anna,Bianchi
Giuseppe,Ferrari
```

Names must be unique. The system treats each row as a single participant.

---

## Winners export format

The exported file looks like this:

```
# Vincitori — Volunteers Closing Party — 24-02-2026

18:12 | Mario Rossi | Spilla Ufficiale Milano Cortina 2026
18:15 | Anna Bianchi | Spilla Ufficiale Milano Cortina 2026
```

This file can be loaded directly in the next session's **exclusion field** to prevent the same people from winning again. The parser reads the middle column (name) and ignores time and prize.

---

## Configuration

All settings are in the setup screen before starting:

| Field | Description |
|---|---|
| Event name | Displayed in the top bar |
| Prize description | Shown on winner reveal and in the exported file |
| Total prizes | How many extractions to run |
| Duration (minutes) | Total event duration — prizes are distributed evenly |
| Participants CSV | Your attendee list |
| Previous winners TXT | Optional — excludes past winners from the pool |

---

## Browser support

Any modern browser with Web Audio API support: Chrome 66+, Firefox 60+, Edge 79+, Safari 14+.

Works completely offline once the page has been loaded (Google Fonts are fetched on first open; if offline, the browser falls back to system fonts gracefully).

---

## Technical notes

- Pure HTML/CSS/JS, single file, zero dependencies, zero build step
- Audio generated via Web Audio API — no external audio files
- Absent participants are removed from the pool permanently (they cannot be re-drawn)
- The spinning name reel during extraction is visual only — it does not affect the draw
- Draw uses `Math.random()` with Fisher-Yates shuffle on load

---

## Origin

This was built live during the preparation for the **Milano Cortina 2026 Winter Olympics Volunteers Closing Party** on February 24, 2026, to handle 60 prize draws across a 3-hour event with ~300 participants.

---

## License

MIT — use it, modify it, redistribute it. A mention is appreciated but not required.

---

*Italian below for participants / Italiano per i partecipanti*

---

## Come funziona (IT)

Sistema di estrazione premi per eventi. File unico HTML, funziona offline, si apre nel browser e si proietta.

**Struttura cartella:**
```
lottery/
├── index.html
└── partecipanti.csv
```

**Formato CSV:** `nome,cognome` per riga, senza intestazione. Accetta virgola o punto e virgola come separatore.

**Flusso:** il sistema distribuisce automaticamente i premi nell'arco della durata configurata. A ogni estrazione compare l'animazione dei cerchi olimpici, poi il reel dei nomi, poi il vincitore. Il presentatore clicca solo PRESENTE o NON PRESENTE.

**Esclusioni sessioni successive:** esporta il file vincitori al termine della festa. Nella sessione successiva caricalo nel campo "Escludi vincitori precedenti" — quei nomi non saranno più nel pool.
