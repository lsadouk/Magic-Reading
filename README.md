# Magic Reading ✨

A free Progressive Web App teaching British English phonics to children aged 5–7, aligned with the **Cambridge Primary Phonics** curriculum (Letters and Sounds, Phases 2–6).

## Features

- **538 decodable words** and **108 sentences** across 6 progressive levels
- **9 learning games**: syllables, word-picture matching, sound discrimination, mixed-up letters, sentence building, hidden word, pairs memory game, read-aloud with voice recognition (en-GB), and twin letters (b/d/p/q) for dyslexia support
- **Tricky Words module**: 60 high-frequency sight words (the, was, said, come...) across 3 difficulty bands
- **Letter Formation module**: waypoint-based multisensory tracing for all 26 lowercase letters, following correct Cambridge handwriting formation
- **6 illustrated decodable stories** with comprehension questions
- **5 reward activities**: jigsaw puzzles (20 scenes), word search, story time, colouring, and a free-draw art studio
- **Parent dashboard**: progress tracking, screen-time controls, and settings
- 100% free, no ads, no account required, works offline once installed

## Live demo

🔗 `https://nour-edu.github.io/magic-reading/`

## Install as an app

Visit the URL on a phone or computer and use **"Add to Home Screen"** (mobile) or the install icon in the address bar (desktop) — the app works offline after the first load.

## Tech stack

Single-file vanilla HTML/CSS/JavaScript — no build step, no dependencies, no backend. Uses the Web Speech API for text-to-speech (en-GB voice) and speech recognition, and the Canvas API for letter tracing and drawing activities. Progress is stored locally via `localStorage`.

## Files

| File | Role |
|------|------|
| `index.html` | The complete application |
| `manifest.json` | PWA identity (name, colours, icons) |
| `sw.js` | Service worker (offline caching) |
| `icon-192.png` | Android app icon |
| `icon-512.png` | High-resolution / Play Store icon |

## Curriculum reference

Built around Cambridge Primary Phonics (Budgell & Ruttle, Cambridge University Press) and the UK Letters and Sounds framework, Phases 2 through 6.

## License

Free for personal, classroom, and non-commercial educational use.
