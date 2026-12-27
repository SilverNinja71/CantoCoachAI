# Claude for Open Source Program — Honest Application Drafts

**Eligibility Check Before Submitting:** Official Claude for Open Source terms require applicants to be **at least 18 years old** (or the legal age of majority in their jurisdiction) and have a **GitHub account at least 2 years old** in good standing. Verify those terms directly before submitting—do **not** apply under an ineligible account or misrepresent age/metrics. These drafts are written cleanly for the **"Don't quite fit? Apply anyway"** path and are ready whenever an eligible maintainer submits.

## 1. Project reach and impact

CantoCoach AI (https://github.com/SilverNinja71/CantoCoachAI) is a newly launched, MIT-licensed open-source web application built as part of **Arias Unlocked**, a student-run classical music education initiative. I want to be completely transparent: it does not yet have large download counts, external PR volume, or dependent repositories.

What it addresses is a real gap in open-source music education: young singers studying classical repertoire (especially foreign-language art songs and arias in Italian, German, and French) rarely have access to free tools that combine **local pitch tracking** with **syllable-level IPA diction guidance** and **structured practice coaching**. Existing solutions are typically paywalled vocal apps, server-hosted tools that upload student voice recordings, or generic AI chat wrappers that cannot measure pitch.

CantoCoach AI solves this as a single, zero-backend HTML5/CSS/JS file powered by local Web Audio API autocorrelation (0 ms API latency, mic audio never leaves the browser), paired with a transparent 3-agent coaching pipeline (**Pitch Analyst → Diction/IPA Coach → Practice Coordinator**) and an instant simulation mode for testing without a microphone. It is designed to benefit **student singers, youth choirs, self-taught learners, and underfunded school music programs** who need free, privacy-respecting practice feedback on any laptop or tablet.

## 2. How will you use the subscription for your project?

If approved, I would use Claude to accelerate open-source development across four concrete areas:

1. **Expanding verified public-domain repertoire presets:** Adding structured phrase data (concert pitches, Hz targets, IPA transcriptions, and diction cues) across Italian, German, French, and English art songs so students can practice beyond the initial four presets.
2. **Improving client-side audio DSP:** Refining pitch tracking accuracy (YIN-style smoothing, octave-error rejection), vibrato stability metrics, and breath-onset detection while keeping everything lightweight and 100% local in the browser.
3. **Accessibility, UX, and automated testing:** Adding keyboard navigation, screen-reader announcements, automated unit tests for pitch/cents calculations, and clear contributor tooling so teachers and vocalists can easily submit new song presets.
4. **Pedagogical documentation:** Writing clear IPA diction guides and contributor documentation aligned with Arias Unlocked's free educational resources.

## 3. Other info

I am a classical/opera singer and the founder of **Arias Unlocked**, a youth-led initiative dedicated to breaking down the language and accessibility barriers that keep students away from classical vocal music. CantoCoach AI extends that mission into open-source software by keeping both the code (MIT License) and the running experience completely free with zero server hosting costs.

- **GitHub Repository:** https://github.com/SilverNinja71/CantoCoachAI
- **Live Demo:** https://silverninja71.github.io/CantoCoachAI/

*(Before submitting: double-check the live official program eligibility terms regarding applicant age—18+ / age of majority—and GitHub account age of 2+ years.)*
