# mycodao-app — Status: Unused / Redirect

> **This repository contains no application code.**
> The MycoDAO product lives across [`MycosoftLabs/MYCODAO`](https://github.com/MycosoftLabs/MYCODAO), [`MycosoftLabs/mindex`](https://github.com/MycosoftLabs/mindex), and [`MycosoftLabs/mycosoft-mas`](https://github.com/MycosoftLabs/mycosoft-mas).

## Where the product actually runs

| Component | Repository | Key paths | Production host |
|---|---|---|---|
| **Blocks terminal / Pulse dashboard** | [MYCODAO](https://github.com/MycosoftLabs/MYCODAO) | `myco-pulse/`, `app/` | `blocks.mycodao.com` |
| **Biobank APIs (tissue, accessions)** | [MYCODAO](https://github.com/MycosoftLabs/MYCODAO) | `app/api/tissue/` | same Next.js app |
| **Realms DAO governance UI** | [MYCODAO](https://github.com/MycosoftLabs/MYCODAO) | `app/api/realms/` | same Next.js app |
| **$MYCO token page + Jupiter swap** | [MYCODAO](https://github.com/MycosoftLabs/MYCODAO) | `app/token/`, `app/api/trading/` | same Next.js app |
| **DAO agent (proposals, voting, treasury)** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `agents/myco_dao_agent.py` (38 KB) | MAS internal |
| **$MYCO token agent + economics** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `agents/crypto/myco_token_agent.py`, `agents/token_economics_agent.py` (27 KB) | MAS internal |
| **OWS wallet system (multi-chain)** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `agents/crypto/ows_wallet_agent.py`, `core/routers/ows_wallet_api.py` (46 KB) | MAS internal |
| **Mycology knowledge graph** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `agents/mycology_knowledge_agent.py` (108 KB) | MAS internal |
| **Species / taxonomy API** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `core/routers/mindex_species_api.py`, `core/routers/taxonomy_api.py` | MAS internal |
| **RaaS (Rewards-as-a-Service)** | [mycosoft-mas](https://github.com/MycosoftLabs/mycosoft-mas) | `raas/` (13 files) | MAS internal |
| **Species database (150K+ fungi taxa)** | [mindex](https://github.com/MycosoftLabs/mindex) | `core.taxon`, `obs.*`, `bio.*` schemas | MINDEX API |
| **MYCODAO data zone (Postgres)** | [mindex](https://github.com/MycosoftLabs/mindex) | `mindex_api/routers/mycodao_zone.py` | MINDEX API |
| **Solana SPL mint config** | [mindex](https://github.com/MycosoftLabs/mindex) | `.env.example` → `MYCA_SOLANA_MINT` | MINDEX config |

### MYCODAO repo structure (the live frontend)

```
MYCODAO/
├── app/                    # Next.js App Router
│   ├── api/
│   │   ├── tissue/         # Biobank: accessions, replates, scan
│   │   ├── realms/         # Solana Realms DAO governance
│   │   ├── pulse/          # Pulse analytics proxy
│   │   ├── trading/        # Token trading
│   │   ├── myco/           # $MYCO token endpoints
│   │   ├── prediction-markets/
│   │   ├── funding/, research/, whales/, news/, ...
│   │   └── health/         # Health check
│   ├── token/              # $MYCO token page (Jupiter swap)
│   ├── t/[accession]       # QR-scannable biobank specimens
│   └── page.js             # Home
├── myco-pulse/             # Vite SPA — Blocks terminal (12+ tabbed views)
├── components/             # React UI
├── lib/                    # Shared utilities
├── supabase/migrations/    # Biobank 3-tier identity model
└── scripts/                # Build, deploy, seed, smoke tests
```

### mycosoft-mas (the DAO + token + species backend)

```
mycosoft-mas/
├── agents/
│   ├── myco_dao_agent.py          # 38 KB — full DAO proposal lifecycle
│   ├── token_economics_agent.py   # 27 KB — pools, staking, rewards
│   ├── mycology_knowledge_agent.py # 108 KB — RDF knowledge graph, NER, semantic search
│   ├── mycology_bio_agent.py      # 32 KB — culture management, bio-data
│   ├── crypto/
│   │   ├── myco_token_agent.py    # balance monitoring, holder analytics
│   │   ├── ows_wallet_agent.py    # 23 KB — multi-chain wallet lifecycle
│   │   ├── dao_treasury_agent.py  # multi-sig treasury
│   │   └── x401_agent_wallet.py   # autonomous agent wallets
│   └── ip_tokenization_agent.py   # 20 KB — IP tokens (ETH/BTC/SOL)
├── core/routers/
│   ├── ows_wallet_api.py          # 46 KB — wallet API (largest router)
│   ├── mindex_species_api.py      # 25 KB — species data layer
│   ├── taxonomy_api.py            # 14 KB — universal life data
│   ├── economy_api.py             # 16 KB — charges, wallets, revenue
│   └── governance_api.py          # multi-stakeholder governance
├── raas/                          # 13 files — Rewards-as-a-Service platform
├── integrations/
│   ├── inaturalist_client.py      # 20 KB — iNaturalist mass ingestion
│   ├── biodiversity_client.py     # BOLD/EOL/CoL/ITIS/WoRMS
│   └── solana_client.py, jupiter_client.py, phantom_client.py, ...
├── ledger/                        # In-memory + PG blockchain, IP-NFT, proofs
├── merkle/                        # MICA Merkleized Cognition Ledger
└── migrations/                    # 40+ SQL files
```

### MINDEX mycodao_zone (data layer)

`mindex_api/routers/mycodao_zone.py` exposes the `mycodao` Postgres schema:

- `GET /meta/myca-data-catalog` — zone registry for MYCA agent discovery
- `GET /mycodao/polymarket-snapshots`, `wallet-stats`, `signal-events`, `ingestion-runs`
- `POST` endpoints for writes from MAS workers

Species database: 150K+ fungi in `core.taxon`, 1.2M+ observations in `obs.*`, traits/genomes/compounds in `bio.*`. ETL from 12+ sources (GBIF, iNaturalist, MycoBank, FungiDB, GenBank, etc.).

## What about the "collect fungi" consumer app?

The GitHub description says *"MycoDAO app rewarding users in $MYCO to find and collect fungi"*. As of 2026-08-31:

- **No field-collection consumer app exists.** No mobile scaffold, no camera → species-ID flow, no forager reward distribution logic.
- The MYCODAO repo references a planned **"MushroomGO"** field app concept, but no code for it has been written.
- The building blocks exist (species DB in mindex, knowledge graph + token economics in MAS, token page in MYCODAO), but they have not been assembled into a consumer collect-and-earn app.
- The MAS `token_economics_agent.py` has REWARD-type pool logic and staking, but no field-collection trigger wiring.

## Recommendation

See [`PLAN.md`](PLAN.md) for the decision: archive this repo and redirect, or repurpose it for the MushroomGO consumer app once Phase 0 decisions are made.

## License

Proprietary — Mycosoft, Inc. See [LICENSE](LICENSE).

## Security

Report vulnerabilities to **security@mycosoft.org**. See [SECURITY.md](SECURITY.md).
