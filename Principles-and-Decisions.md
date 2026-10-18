# Principles and decisions

## Design principles
1. **The script is canonical, audio is a render.** Any track can be regenerated from its recipe. Lyric prep may re-break lines, never change a word (a gate enforces it).
2. **Render offline, serve static.** No AI cost or latency per play.
3. **A human gate before publish.** Rejections keep their reason.
4. **Rights first.** No recorded licence, no ingest. Every track carries provenance, shown in the app.
5. **No account needed to listen.**
6. **Offline first.** A book downloads with one tap.

## Selected decisions (from [docs/DECISIONS.md](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/DECISIONS.md))
| ID | Decision |
|---|---|
| R-5 | Pilot corpus is ten Blake poems |
| R-6 | Two formats per track: Opus first, AAC for Safari/older iOS (picked with `canPlayType`) |
| R-8 | A check that can't run reports `skipped`, never `pass` |
| R-9 | Auto-approval is possible but marked `auto:*`, and `publish` refuses it without `--allow-auto` |
| R-10 | Share links go to a generated per-poem HTML page so previews show the real title |
| R-11 | Studio store is a JSON file behind a `Store` interface (Supabase would be another implementation) |
| R-12 | Alignment is a token stream with a declared kind (lines, drum pads, chord shapes) |
| R-13 | Accuracy is judged on what was sung; clipping means a flat top, not a loud peak |

## Music-model decision
The bake-off ([runbook and gate](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/BAKEOFF.md)) decides whether a real model is worth it. Two docs-only PRs on music providers and an ElevenLabs Music test are open (#7, #8); the music review is set for 2 Nov 2026.
