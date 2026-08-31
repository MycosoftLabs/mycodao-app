# mycodao-app — Status: Unused / Redirect

> **This repository contains no application code.**
> The MycoDAO product lives in [`MycosoftLabs/MYCODAO`](https://github.com/MycosoftLabs/MYCODAO).

## Where the product actually runs

| Component | Repository | Production host |
|---|---|---|
| **DAO dashboard + Pulse analytics** | [MycosoftLabs/MYCODAO](https://github.com/MycosoftLabs/MYCODAO) | `blocks.mycodao.com` |
| **Tissue / Biobank APIs** | [MycosoftLabs/MYCODAO](https://github.com/MycosoftLabs/MYCODAO) — `app/api/tissue/` | (same Next.js app) |
| **Realms DAO governance** | [MycosoftLabs/MYCODAO](https://github.com/MycosoftLabs/MYCODAO) — `app/api/realms/` | (same Next.js app) |
| **MYCODAO data zone (Postgres)** | [MycosoftLabs/mindex](https://github.com/MycosoftLabs/mindex) — `mindex_api/routers/mycodao_zone.py` | MINDEX API |
| **MAS / MYCA agent services** | [MycosoftLabs/mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | MAS internal |
| **Token page + trading** | [MycosoftLabs/MYCODAO](https://github.com/MycosoftLabs/MYCODAO) — `app/token/`, `app/api/trading/` | `blocks.mycodao.com` |

### MYCODAO repo structure (the real codebase)

```
MYCODAO/
├── app/                    # Next.js App Router
│   ├── api/
│   │   ├── tissue/         # Biobank: accessions, replates, scan
│   │   ├── realms/         # DAO governance
│   │   ├── pulse/          # Pulse analytics proxy
│   │   ├── trading/        # Token trading
│   │   ├── myco/           # $MYCO token endpoints
│   │   ├── prediction-markets/
│   │   ├── funding/, research/, whales/, news/, ...
│   │   └── health/         # Health check
│   ├── token/              # Token page
│   └── page.js             # Home
├── myco-pulse/             # Vite SPA — AI Studio Pulse dashboard
├── components/             # React UI
├── lib/                    # Shared utilities
├── supabase/migrations/    # Database schema
├── config/, content/, data/, types/
└── scripts/                # Build, deploy, seed, smoke tests
```

### MINDEX mycodao_zone (data layer)

`mindex_api/routers/mycodao_zone.py` exposes a FastAPI router with:

- `GET /meta/myca-data-catalog` — zone registry for MYCA agent discovery
- `GET /mycodao/polymarket-snapshots` — prediction-market snapshots
- `GET /mycodao/wallet-stats` — wallet analytics
- `GET /mycodao/signal-events` — signal intelligence
- `GET /mycodao/ingestion-runs` — ETL tracking
- `POST` endpoints for writes from MAS workers

Tables live in the `mycodao` Postgres schema within MINDEX.

## What about the "collect fungi" consumer app?

The GitHub description for this repo says *"MycoDAO app rewarding users in $MYCO to find and collect fungi"*. As of this audit (2026-08-31), **no such consumer app exists in any Mycosoft repository**:

- A GitHub code search for `"collect fungi"` across `website`, `mindex`, `mycosoft-mas`, and `MYCODAO` returns zero results.
- MYCODAO contains tissue/biobank APIs (lab inventory, accessions, replates) but no field-collection or forager-reward flow.
- No mobile app scaffold, no Expo/React Native code, and no reward-distribution logic exist anywhere.

The "collect fungi for $MYCO rewards" concept is aspirational — it has not been built yet.

## Recommendation

See [`PLAN.md`](PLAN.md) for the decision: archive this repo and redirect to MYCODAO, or repurpose it if/when a distinct consumer app is greenlit.

## License

Proprietary — Mycosoft, Inc. See [LICENSE](LICENSE).

## Security

Report vulnerabilities to **security@mycosoft.org**. See [SECURITY.md](SECURITY.md).
