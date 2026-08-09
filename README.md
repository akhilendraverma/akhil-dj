# 🎧 AKHIL DJ — Auto Half-Play Mode

A fully browser-based **DJ mixing application** built as a single HTML file. It runs entirely in the browser with no installation, no server, and no dependencies to build — just open it and load your tracks. Powered by the Web Audio API, it features dual decks, real-time EQ and crossfading, BPM detection, and an automatic DJ mode that mixes your library hands-free.

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Made with](https://img.shields.io/badge/made%20with-HTML%20%2B%20Web%20Audio%20API-orange) ![No build](https://img.shields.io/badge/build-none%20required-blue)

---

## ✨ Features

- **Dual decks (A & B)** — load and play two tracks simultaneously for seamless mixing.
- **Auto DJ mode** — automatically loads, plays, and crossfades through your library with no manual input.
- **Auto Half-Play mode** — plays a portion of each track before smoothly transitioning to the next, ideal for previews and continuous party sets.
- **Crossfader** — manual control plus animated automatic crossfades between decks with an adjustable crossfade time.
- **3-band EQ per deck** — independent Low / Mid / High control on each deck.
- **BPM detection & sync** — estimates each track's BPM and can beat-sync the two decks.
- **Pitch control** — adjust playback speed / pitch per deck.
- **Waveform displays** — overview and zoomed waveform views with position markers and cue points.
- **Looping** — auto-loop with adjustable loop size.
- **Searchable track library** — load multiple files and search/filter them, with a "Now Playing" and up-next queue.
- **Skip & manual next** — jump tracks or manually choose what plays next, even in auto mode.

---

## 🚀 Getting Started

### Option 1 — Just open it

1. Download `index.html` (or `akhil_dj_v6.html`).
2. Double-click to open it in a modern browser (Chrome or Edge recommended).
3. Click **Load Files** and select your audio tracks (MP3, WAV, etc.).
4. Press play — or turn on **Auto DJ** and let it run.

> **Note:** Your audio files stay on your device. Nothing is uploaded anywhere — all processing happens locally in your browser.

### Option 2 — Play it online (GitHub Pages)

If hosted via GitHub Pages, the app runs live in the browser at:

```
https://akhilendraverma.github.io/akhil-dj/
```

---

## 🎛️ How to Use

| Control | What it does |
|---|---|
| **Load Files** | Import audio tracks into the library. |
| **Deck A / Deck B** | The two independent players you mix between. |
| **Crossfader** | Blend audio between Deck A and Deck B. |
| **EQ (Low / Mid / High)** | Shape the sound of each deck. |
| **Sync** | Match the BPM of both decks. |
| **Pitch** | Speed up or slow down a deck. |
| **Auto DJ** | Hands-free mode — auto-loads and crossfades through the library. |
| **Full / Half** | Toggle whether a track plays in full or in Half-Play preview mode. |
| **Next / Skip** | Advance to the next track manually. |

---

## 🛠️ Built With

- **HTML5** — single-file structure.
- **CSS3** — custom neon/dark DJ interface (Rajdhani, Bebas Neue, Share Tech Mono fonts).
- **JavaScript (vanilla)** — all logic, no frameworks.
- **Web Audio API** — audio graph, gain nodes, biquad filters (EQ), and real-time processing.
- **Canvas API** — waveform rendering and VU meters.

No frameworks, no build tools, no `npm install` — everything is in one file.

---

## 📋 Requirements

- A modern desktop browser (**Chrome** or **Edge** recommended for best Web Audio support).
- Audio files on your device to load and mix.

---

## ⚠️ Notes & Limitations

- Best experienced on desktop; mobile browsers have limited Web Audio support.
- BPM detection is an estimate and may not be exact for every track.
- Large audio libraries load into memory, so very large files may take a moment to decode.

---

## 📄 License

This project is released under the MIT License — free to use, modify, and share.

---

## 👤 Author

**Akhilendra Verma**
GitHub: [@akhilendraverma](https://github.com/akhilendraverma)

---

*Built for the love of music. 🎶 Load it up, hit Auto DJ, and let it ride.*
