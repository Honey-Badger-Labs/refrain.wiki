# Workflows

No scheduled jobs. All times SAST (UTC+2).

| Workflow | File | Runs | What it does |
|---|---|---|---|
| CI | `.github/workflows/ci.yml` | Push to `main`, every PR, manual | Lint, typecheck, tests, `refrain verify` on the published library, listener build, Playwright smoke test, `npm audit` (non-blocking) |
| Pages | `.github/workflows/pages.yml` | Push to `main`, manual | Builds and deploys the listener to GitHub Pages |
| Bake-off | `.github/workflows/bakeoff.yml` | **Manual only** | The only job that spends money. You must type `spend` and set a hard US-dollar ceiling (default 5); the run stops rather than pass it. Compares music providers on word accuracy and cost per usable track |

The bake-off runs in Actions because the provider key lives in an environment secret, which can't be read back out anywhere else.
