# Refrain

A static-first PWA that streams a pre-rendered audio library: public-domain text, set to music, checked by a person, then played with the words following the audio. Nothing is generated while you listen, so the runtime is a CDN and a folder of files.

**Status: active (paused on the music-model decision).** The app is live with **placeholder audio** made by the repo's own synthesiser, labelled as placeholders everywhere. Whether any music model sings the words accurately enough is the open question, answered by the bake-off (`refrain bakeoff`). Latest feature work (16 Oct 2026): chords over lyrics, key and tempo, A-B loop, half speed with pitch kept.

| | |
|---|---|
| Live app | https://honey-badger-labs.github.io/refrain/ |
| Pilot corpus | Ten William Blake poems (public domain) |
| Stack | React + TypeScript + Vite + Tailwind PWA; Node pipeline; Vitest |
| Licence | Code MIT; texts public domain, recorded per corpus |

## Pages
- [[Live URLs|Live-URLs]]
- [[Repo structure and running it|Repo-Structure]]
- [[Workflows|Workflows]]
- [[Principles and decisions|Principles-and-Decisions]]
- [[Insights|Insights]]
