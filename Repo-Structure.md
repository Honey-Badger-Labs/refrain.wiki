# Repo structure and running it

| Path | What it is |
|---|---|
| `apps/listener` | The public app. React + TypeScript + Vite + Tailwind, PWA, offline downloads. Deployed to Pages |
| `apps/studio` | The private QC page, run locally against the local store. Never deployed |
| `packages/catalogue` | The contract between them: record schemas, catalogue building, route parsing, integrity hashing |
| `packages/pipeline` | Batch pipeline + CLI: ingest, chunk, lyric prep, render, auto checks, publish, verify, bake-off |
| `content/` | Source texts and render presets |
| `data/` | Local studio store (`store.json`) |
| `docs/` | [Architecture](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/ARCHITECTURE.md), [Pipeline](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/PIPELINE.md), [Bake-off](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/BAKEOFF.md), [Security gate](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/SECURITY-GATE.md), [Decisions](https://github.com/Honey-Badger-Labs/refrain/blob/main/docs/DECISIONS.md) |
| `scripts/`, `test/` | Smoke script and tests |

## Run
```bash
npm install
npm run pilot        # ingest, render 40 tracks, check, publish, verify (~3 min; needs ffmpeg with libopus)
npm run dev          # listener on http://localhost:5173
```

## Test and check
```bash
npm test             # Vitest
npm run typecheck
npm run lint
npm run build        # production build of the listener
npm run smoke
```

## Review candidates
```bash
npm run pipeline -- render --force
npm run studio       # API on :5174, review page on :5173
```
Space plays, `j`/`k` move, `a` approves, `1`–`5` reject with a reason. Verdict, reviewer and reason go into the track's provenance record.

## Pipeline CLI
`ingest` → `render` → `approve` / `reject` → `publish` → `verify`; plus `status` and `bakeoff`. `publish` refuses auto-only approvals unless `--allow-auto`.

## Deploy
Push to `main` → **Pages** workflow builds the listener and deploys it.
