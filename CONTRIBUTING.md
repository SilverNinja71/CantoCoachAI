# Contributing to CantoCoach AI

Thank you for helping keep classical vocal & diction coaching free and accessible! Contributions are welcome from **vocalists, diction coaches, music teachers, and audio/DSP developers**.

## Ways to Contribute

1. **Add public-domain aria or warm-up presets** (Italian, German, French, English, Spanish, Latin).
2. **Verify IPA transcriptions & English-speaker vowel traps** against trusted diction references.
3. **Improve client-side DSP** (e.g., YIN pitch tracking refinement, vibrato rate/extent estimation, breath-onset detection).
4. **Accessibility & mobile polish** (keyboard navigation, screen-reader labels, high-contrast themes).

## Song Preset JSON Schema

Each entry in `PHRASES` inside `index.html` (and `cantocoach_ai.html`) follows this schema:

```json
{
  "id": "unique-kebab-case-id",
  "title": "Aria Title — Opening Phrase (Key, Composer)",
  "language": "Italian",
  "composer": "Composer · Key · Tempo Marking",
  "tempo": 60,
  "notes": [
    {
      "label": "Ca-",
      "note": "Bb4",
      "freq": 466.16,
      "ipa": "[ˈkaː]",
      "vowel": "Open Italian [a]",
      "cue": "Short, actionable placement or breath cue.",
      "trap": "Most common English-speaker diction or tuning trap.",
      "simBias": -6
    }
  ]
}
```

### Field Notes

- `freq`: Concert pitch frequency in Hz (A4 = 440.00 Hz, equal temperament).
- `ipa`: Standard International Phonetic Alphabet transcription wrapped in brackets `[...]`.
- `simBias`: Small integer (`-25` to `+25`) representing a realistic cents deviation used when someone tests **Simulate Demo** without a microphone.
- **Public domain only:** Only submit public-domain classical repertoire, traditional folk melodies, or original vocal exercises.

## Local Verification Before Opening a PR

1. Test your updated HTML in a modern browser (both **Simulate Demo** and **Ref Tone**).
2. Verify there are zero JavaScript console errors.
3. Confirm mic audio remains 100% client-side and no API keys or secrets are committed.
4. Keep UI changes clean, high-contrast, and free of unnecessary external dependencies.

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
