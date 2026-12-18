# SPOT-TTS — audio samples

## Contents
| folder | what |
|---|---|
| `audio/focus/` | single-word focus, SPOT-TTS vs. baselines (neutral + marked render per system, plus the recording) |
| `audio/moving/` | one sentence with each word marked in turn |
| `audio/graded/` | one word at strength p = 1–4 (3 and 4 extrapolated) |
| `audio/multi/` | several marked words with different strengths |
| `audio/neutral/` | unmarked speech: recording, SPOT-TTS, B1, B5 IndicF5, B6 Indic Parler-TTS |
| `audio/pause/` | focus with and without focus-driven pauses |
| `audio/lambda/` | duration-limited focus, λ_d = 0 / 0.25 / 0.5 / 0.75 / 1 |
| `audio/strength/` | strength sweep p = 0.5–3 for SPOT-TTS, B3, B4 |
| `audio/compose/` | 2–3 marked words: sum vs. context-averaged rule, ± λ_d 0.25, B3, B4 (one folder per system/rule) |

All files are 16-bit mono WAV, loudness-normalised to -23 LUFS (peak ≤ -1 dBFS). Sections 1, 2, 5–9: 16 kHz;
sections 3, 4: 24 kHz. Samples of sections 1, 2, 5–9 were chosen by a fixed-seed random draw (not cherry-picked)
among test sentences of 7–12 words, with a random content word as the focus target.
Recordings are from the SYSPIN Hindi corpus.
