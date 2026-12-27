# CantoCoach AI

[![Live Demo](https://img.shields.io/badge/Live_Demo-Launch_CantoCoach_AI-1e1915?style=for-the-badge)](https://silverninja71.github.io/CantoCoachAI/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-SilverNinja71%2FCantoCoachAI-d4a017?style=for-the-badge&logo=github)](https://github.com/SilverNinja71/CantoCoachAI)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

> **1-Click Live Demo:** [**https://silverninja71.github.io/CantoCoachAI/**](https://silverninja71.github.io/CantoCoachAI/) — open directly in your browser with no install, no account, and no API key required.

A free, open-source, browser-based **multi-agent classical vocal & diction coach** built for **ForgeHacks December 2026** (**AI + Education** track & **The Vixentio Prize**) and maintained as an open-source educational initiative from **Arias Unlocked**.

## Problem

Young singers studying classical repertoire (Italian, German, French) face two immediate barriers between weekly lessons:

1. **Intonation blind spots:** Catching subtle flat or sharp drift (±15–25¢) on sustained vowels before muscle tension sets in.
2. **Foreign-language diction:** Translating syllable-level IPA and avoiding common English-speaker vowel traps (like diphthongs or dark `[a]`).

Private coaching is expensive, and most apps either upload voice recordings to proprietary servers or wrap a single LLM prompt in a generic chatbot.

## Solution

Launch the live app at [**https://silverninja71.github.io/CantoCoachAI/**](https://silverninja71.github.io/CantoCoachAI/) (or open `index.html` / `cantocoach_ai.html` locally) and start singing—or click **Simulate Demo** to run a full phrase without a microphone:

- **Real-time Web Audio API Pitch Tracker:** Local autocorrelation pitch detection showing nearest note name, exact frequency (Hz), cents deviation (±50¢), and a live high-DPI Canvas stability sparkline.
- **Triangle-Wave Reference Tone:** Instant ear-training pitch reference for any syllable in the active aria or warm-up.
- **Classical Aria & Warm-Up Presets:** Includes *Caro mio ben* opening phrase (Giordani, E♭ major, Larghetto ♩=60), *O mio babbino caro* (Puccini), *Italian 5-Vowel Legato Warm-Up*, and *Du bist die Ruh* (Schubert).
- **Modular 3-Agent Pipeline:** Visible JSON handoff trace across three specialized agents, running instantaneously via an offline heuristic engine or optionally calling `gemini-2.5-flash` with a user-provided client-side API key.

## 3-Agent Architecture (Vixentio Multi-Agent Tie-In)

```text
Mic / Simulated Vocal Contour (Web Audio API, local DSP)
        │
        ▼
[Agent 1] Pitch Analyst Agent
   - Computes signed cents bias, ±15¢ accuracy %, stability σ, and weakest intervals
        │  (Structured JSON payload)
        ▼
[Agent 2] Diction & IPA Coach Agent
   - Maps weakest syllable to IPA, vowel shape, placement cue, and English-speaker trap
        │  (Structured JSON payload)
        ▼
[Agent 3] Practice Coordinator Agent
   - Synthesizes Agent 1 + Agent 2 into an adaptive 5-minute rehearsal drill plan
   - Zero-key Offline Heuristic mode OR optional client-side Gemini 2.5 Flash API
```

Every analysis exposes the live JSON passed between all three agents inside **Agent Handoff Trace** (with one-click copy).

## Zero-Backend Privacy Note

- **Audio never leaves your browser.** All pitch detection and stability math run locally via Web Audio API and JavaScript.
- **No accounts, no tracking, no server storage.**
- **Optional API key stays in memory only.** If you switch to **Live Gemini API** mode and enter a key, it is used directly for that session request and is never written to `localStorage`, cookies, or any backend.

## Quickstart & Live Demo

1. **Instant browser launch (GitHub Pages):** Open [**https://silverninja71.github.io/CantoCoachAI/**](https://silverninja71.github.io/CantoCoachAI/) in Chrome, Safari, or Edge.
2. **Instant local open:** Download `index.html` (or `cantocoach_ai.html`) from [**https://github.com/SilverNinja71/CantoCoachAI**](https://github.com/SilverNinja71/CantoCoachAI) and open it directly in any modern browser.
3. **With microphone access (recommended in Chromium):**

   ```bash
   python3 -m http.server 8000
   # Open http://localhost:8000/index.html
   # (or http://localhost:8000/cantocoach_ai.html)
   ```

4. **Testing without a mic:** Click **Simulate Demo** to play a realistic vocal contour across *Caro mio ben* with vibrato and intentional slight drift, automatically triggering all three agents.

## Timed 2:30 Devpost Demo Video Script

Target length: **2:15–2:40** (ForgeHacks requires **≤ 3:00**, public or unlisted YouTube/Vimeo).

- **0:00–0:25 — Hook & Problem:** *"Classical singing shouldn't require a $150/hr coach just to check if your vowel is open and your note is in tune. I'm Antonio, a student opera singer and founder of Arias Unlocked, and I built CantoCoach AI."*
- **0:25–1:05 — Live Mic + Sparkline:** Select *Caro mio ben* (E♭ major). Tap **Ref Tone** on mio (C5), then click **Start Mic** and sing the opening phrase (dipping slightly flat on mio). Point to the cents needle and red drift dot on the sparkline.
- **1:05–1:50 — 3-Agent Handoff & Vixentio Tie-In:** Click **Stop Mic** (auto-runs agents). Walk through Pitch Analyst → Diction/IPA Coach → Practice Coordinator's 5-minute drill plan. Open **Agent Handoff Trace** to show the exact structured JSON passed between agents.
- **1:50–2:30 — Zero-Mic Fallback & Open-Source Impact:** Click **Simulate Demo** to prove judges can test without a mic or API key. Close on the MIT-licensed repo link (`https://github.com/SilverNinja71/CantoCoachAI`) and Arias Unlocked's mission to make classical music education free.

## Contributing & License

Contributions from vocalists, pedagogues, and DSP developers are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md) for the song preset JSON schema.

Released under the [MIT License](LICENSE) © 2026 Antonio Lin / Arias Unlocked.
