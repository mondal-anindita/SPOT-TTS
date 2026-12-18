# Udātta — audio samples

Static demo page for the paper *Udātta: Controllable Word Prominence for Hindi Text-to-Speech with a Superpositional Prominence Operator*.

## Publish with GitHub Pages
1. Create a new public repository (e.g. `udatta-demo`) on GitHub.
2. Upload the **contents** of this folder (`index.html`, `assets/`, `audio/`, `.nojekyll`, `README.md`) to the repository
   root, e.g.
   ```bash
   cd demo_site
   git init && git add . && git commit -m "Udatta audio demo"
   git branch -M main
   git remote add origin https://github.com/<user>/udatta-demo.git
   git push -u origin main
   ```
   (Uploading through the GitHub web interface also works, but it accepts at most 100 files per upload and the site has
   ~1,000 files, so `git push` is much easier. Every file is far below GitHub's 100 MB per-file limit.)
3. Repository *Settings → Pages → Build and deployment*: Source "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The page appears at `https://<user>.github.io/udatta-demo/` after a minute.

## Contents
| folder | what |
|---|---|
| `audio/focus/` | single-word focus, Udātta vs. baselines (neutral + marked render per system, plus the recording) |
| `audio/moving/` | one sentence with each word marked in turn |
| `audio/graded/` | one word at strength p = 1–4 (3 and 4 extrapolated) |
| `audio/multi/` | several marked words with different strengths |
| `audio/neutral/` | unmarked speech: recording, Udātta, B1, B5 IndicF5, B6 Indic Parler-TTS |
| `audio/pause/` | focus with and without focus-driven pauses |
| `audio/lambda/` | duration-limited focus, λ_d = 0 / 0.25 / 0.5 / 0.75 / 1 |
| `audio/strength/` | strength sweep p = 0.5–3 for Udātta, B3, B4 |
| `audio/compose/` | 2–3 marked words: sum vs. context-averaged rule, ± λ_d 0.25, B3, B4 (one folder per system/rule) |

All files are 16-bit mono WAV, loudness-normalised to -23 LUFS (peak ≤ -1 dBFS). Sections 1, 2, 5–9: 16 kHz;
sections 3, 4: 24 kHz. Samples of sections 1, 2, 5–9 were chosen by a fixed-seed random draw (not cherry-picked)
among test sentences of 7–12 words, with a random content word as the focus target.
Recordings are from the SYSPIN Hindi corpus.
