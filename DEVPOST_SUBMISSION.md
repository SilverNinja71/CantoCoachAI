# Devpost Submission — CantoCoach AI

**Event:** ForgeHacks December 2026 (closes Sunday, Dec 27, 2026 @ 9:00 AM PST)  
**Track:** AI + Education  
**Special Prize Target:** The Vixentio Prize ($100 cash — multi-agent coordination)  
**Tagline:** Multi-agent classical vocal & diction coach running live Web Audio DSP right in your browser.  
**Live Demo:** https://silverninja71.github.io/CantoCoachAI/  
**Source Code (MIT):** https://github.com/SilverNinja71/CantoCoachAI

## Inspiration

As a classical singer and founder of **Arias Unlocked** (a youth classical music nonprofit), I saw firsthand how tough it is for young singers to practice between weekly lessons. Foreign-language diction (Italian, German, French) and subtle intonation drift (±15–25¢) are hard to catch by ear alone—and private coaching isn't affordable for every student.

## What It Does

**CantoCoach AI** is a zero-backend, single-page web app ([try it live](https://silverninja71.github.io/CantoCoachAI/)) that gives students instant intonation and diction feedback:

1. **Real-Time Pitch Tracking:** Uses the Web Audio API and local autocorrelation to measure fundamental frequency (Hz), nearest note, cents deviation (±50¢), and a live high-DPI Canvas stability sparkline.
2. **Ear-Training Reference Tone:** Plays a soft triangle-wave reference pitch for any syllable in the selected aria or warm-up.
3. **Classical Presets:** Opens with the authentic E♭ major opening phrase of *Caro mio ben* (Giordani), plus *O mio babbino caro* (Puccini), an *Italian 5-Vowel Legato Warm-Up*, and *Du bist die Ruh* (Schubert).
4. **Zero-Mic Demo Mode:** Judges and visitors can click **Simulate Demo** to run a realistic vocal contour and test the entire multi-agent pipeline immediately without granting microphone access.

## How We Built It (Vixentio Multi-Agent Tie-In)

Built fresh during ForgeHacks December 2026 using zero-dependency HTML5, CSS, and JavaScript. Rather than wrapping a single LLM prompt in a chat box, CantoCoach AI coordinates **three specialized client-side agents** passing structured JSON:

- **Agent 1 — Pitch Analyst Agent:** Aggregates live DSP samples to compute signed cents bias, ±15¢ accuracy %, stability variance (σ), and the weakest syllables.
- **Agent 2 — Diction / IPA Coach Agent:** Targets the weakest syllable with verified IPA, vowel placement cues, and the top English-speaker trap.
- **Agent 3 — Practice Coordinator Agent:** Synthesizes both agents' JSON outputs into an adaptive 5-minute rehearsal drill plan. Runs instantly via an offline heuristic engine or optionally calls `gemini-2.5-flash` using a user-supplied client-side API key (kept in memory only).

Every run exposes the exact JSON passed between agents inside the **Agent Handoff Trace** panel.

## Challenges We Ran Into

- Balancing responsive live pitch updates without jittery needle noise by adding an RMS volume gate and parabolic interpolation inside the autocorrelation loop.
- Keeping the app **100% client-side** for student voice privacy while still letting judges test reliably without a microphone or API key.

## Accomplishments That We're Proud Of

- Zero-latency local DSP paired with genuine, visible multi-agent orchestration.
- A clean, distraction-free interface with generous whitespace, tabular numerals, and real classical pedagogy rooted in *Caro mio ben*.
- MIT-licensed, zero-cost deployment via [GitHub Pages](https://silverninja71.github.io/CantoCoachAI/) and [open-source GitHub](https://github.com/SilverNinja71/CantoCoachAI) that any student or choir director can open from a single HTML file.

## What We Learned

Designing multi-agent systems works best when deterministic signal processing (Web Audio DSP) feeds clean, structured JSON to downstream coaching logic—turning noisy real-world audio into actionable, repeatable drills.

## What's Next for CantoCoach AI

- Adding French mélodie, Mozart aria, and community-contributed presets via our JSON schema in [CONTRIBUTING.md](CONTRIBUTING.md).
- Enhancing vibrato rate/extent separation and breath-onset detection.
- Integrating CantoCoach AI into free **Arias Unlocked** workshops for youth singers.
