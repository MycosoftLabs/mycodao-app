# PLAN.md — mycodao-app — 2026-08-31

## Audit Summary

This repo (`MycosoftLabs/mycodao-app`) was created as a placeholder for a consumer app described as *"MycoDAO app rewarding users in $MYCO to find and collect fungi"*. As of this audit, it contains no application code — only LICENSE, NOTICE, SECURITY.md, and a stub README.

The entire MycoDAO product already lives in other repositories. There is nothing to consolidate here; there is no orphaned app code sitting in sibling repos waiting to be moved.

## Where the MycoDAO code actually lives

### MycosoftLabs/MYCODAO (primary — Next.js + Vite)

The canonical DAO codebase. Production host: `blocks.mycodao.com`.

| Path | What it is |
|---|---|
| `app/page.js` | Home page |
| `app/token/` | $MYCO token page |
| `app/api/tissue/` | Biobank: accessions, replates, scan, admin |
| `app/api/tissue/biobank/` | Biobank inventory endpoints |
| `app/api/realms/daos/` | DAO governance (Realms) |
| `app/api/pulse/` | Pulse analytics proxy to MAS |
| `app/api/trading/` | Token trading endpoints |
| `app/api/myco/` | $MYCO token endpoints |
| `app/api/prediction-markets/` | Polymarket integration |
| `app/api/funding/` | Funding/research data |
| `app/api/research/`, `researchhub/` | Research aggregation |
| `app/api/news/`, `podcasts/`, `whales/` | Content feeds |
| `app/api/ohlc/`, `tickers/` | Market data |
| `app/api/health/` | Health check |
| `myco-pulse/` | AI Studio Pulse — Vite SPA dashboard |
| `components/` | React UI components |
| `lib/` | Shared utilities |
| `supabase/migrations/` | Database schema (Supabase) |
| `scripts/` | Deploy, seed, smoke tests |

### MycosoftLabs/mindex (data layer — FastAPI + Postgres)

`mindex_api/routers/mycodao_zone.py` provides the MYCODAO data zone:

| Endpoint | Purpose |
|---|---|
| `GET /meta/myca-data-catalog` | Zone registry — MYCA agent discovery |
| `GET /mycodao/polymarket-snapshots` | Prediction-market snapshot reads |
| `GET /mycodao/wallet-stats` | Wallet analytics reads |
| `GET /mycodao/signal-events` | Signal intelligence reads |
| `GET /mycodao/ingestion-runs` | ETL run tracking |
| `POST .../polymarket-snapshots` | Write from MAS workers |
| `POST .../ingestion-runs/start`, `.../finish` | ETL lifecycle |
| `POST .../x402-audit` | x402 payment audit log |

Tables: `mycodao.polymarket_market_snapshots`, `wallet_stats`, `market_scores`, `signal_events`, `ingestion_runs`, `telegram_messages`, `realms_proposal_mirror`, `x402_audit_log`.

### MycosoftLabs/mycosoft-mas (agent services)

MAS (Mycosoft Autonomous System) provides backend agent services that MYCODAO calls. Biobank webhook integrations and MYCA data-catalog consumers live here.

## What does NOT exist anywhere

The following features described by this repo's GitHub description have **not been built** in any Mycosoft repository:

- **Field collection app** — no mobile/camera-based fungi collection UI
- **Species identification flow** — no camera → AI → species-match pipeline for foragers
- **$MYCO reward distribution** — no on-chain or off-chain reward logic for field contributions
- **Community validation** — no peer-review flow for verifying field submissions
- **Forager user accounts** — no consumer-facing auth or profile system separate from the dashboard

The MYCODAO biobank (`app/api/tissue/`) is a **lab inventory system** (accessions, replates, scan), not a field-collection app.

## Recommendation: Archive this repo

**Default action: archive `mycodao-app` and update its GitHub description to redirect.**

Rationale:
1. The DAO product is fully housed in `MYCODAO` and `mindex`. There is no orphaned code to rescue.
2. The "collect fungi for rewards" consumer app is an unrealized concept, not scattered code.
3. Keeping an empty repo with a promising description creates confusion — it suggests work exists that does not.

### Archive steps

1. Merge this PR (replaces stub README with honest redirect, adds this PLAN).
2. Update the GitHub repo description to: `"[Archived] See MycosoftLabs/MYCODAO — the live MycoDAO product at blocks.mycodao.com"`.
3. Archive the repo via GitHub settings.

## Alternative: Repurpose for a future consumer app

If Mycosoft decides to build the field-collection / forager-reward app, this repo could be repurposed. In that case:

### Phase 0 — Decision (before writing code)
- [ ] Decide: native mobile (React Native / Expo) vs. PWA vs. feature inside MYCODAO
- [ ] Define MVP scope: camera ID only? Or full collect → verify → reward loop?
- [ ] Decide token mechanics: on-chain SPL transfer? Off-chain points? Hybrid?
- [ ] Identify which MINDEX and MYCODAO APIs the app would call

### Phase 1 — Scaffold
- [ ] Initialize chosen framework in this repo
- [ ] Set up CI, linting, environment config
- [ ] Wire auth (shared with MYCODAO Supabase or standalone?)
- [ ] Connect to MINDEX species data for identification

### Phase 2 — Core collection flow
- [ ] Camera capture + GPS tagging
- [ ] Species suggestion (call MINDEX or MAS AI)
- [ ] Observation submission (substrate, habitat, photos)
- [ ] Storage: Supabase? MINDEX? New schema?

### Phase 3 — Verification + rewards
- [ ] Community validation queue
- [ ] $MYCO reward distribution (requires on-chain integration)
- [ ] User profile / collection history

### Definition of done (v0)
- [ ] A user can photograph a fungus, get a species suggestion, and submit an observation
- [ ] Submissions are stored and visible in a personal history
- [ ] At least one reviewer can verify/reject a submission
- [ ] Verified submissions trigger a (testnet) $MYCO reward

**None of Phase 1–3 should begin until Phase 0 decisions are made.** Until then, this repo should remain archived with this PLAN as the decision record.
