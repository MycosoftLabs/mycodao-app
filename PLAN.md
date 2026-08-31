# PLAN.md — mycodao-app — 2026-08-31

## Audit Summary

This repo (`MycosoftLabs/mycodao-app`) was created as a placeholder for *"MycoDAO app rewarding users in $MYCO to find and collect fungi"*. It contains no application code — only LICENSE, NOTICE, SECURITY.md, and a stub README.

A full audit of four sibling repos reveals the MycoDAO product is already large and distributed. The building blocks for a collect-fungi consumer app exist but have never been assembled. A planned "MushroomGO" field app is referenced in MYCODAO but unbuilt.

## Complete source map

### MycosoftLabs/MYCODAO — Live frontend (Next.js + Vite)

Production: `blocks.mycodao.com`. Supabase backend with 3-tier biobank identity model (taxa → strains → accessions).

| Path | What | Consumer-app relevance |
|---|---|---|
| `app/token/` | $MYCO token page with Jupiter swap | Direct — token display |
| `app/t/[accession]` | QR-scannable biobank specimen pages | Possible — specimen browsing |
| `app/api/tissue/` | Biobank CRUD (accessions, replates, scan, admin) | Lab-only, not field collection |
| `app/api/tissue/biobank/` | Biobank inventory endpoints | Lab-only |
| `app/api/realms/daos/` | Solana Realms governance (proposals, treasury, members) | Indirect — governance participation |
| `app/api/myco/` | $MYCO token data endpoints | Direct — token balance/info |
| `app/api/trading/` | Token trading | Indirect |
| `app/api/prediction-markets/` | Polymarket integration | Dashboard-only |
| `app/api/funding/`, `research/`, `researchhub/` | DeSci research funding pipeline | Dashboard-only |
| `app/api/news/`, `podcasts/`, `whales/` | Content feeds | Dashboard-only |
| `app/api/ohlc/`, `tickers/` | Market data | Dashboard-only |
| `app/api/health/` | Health check | Infrastructure |
| `myco-pulse/` | Blocks terminal — Vite SPA, 12+ tabbed views | Dashboard-only |
| `supabase/migrations/` | DB schema: taxa, strains, accessions, events, transfers, contaminations, experiments, scientists, access grants | Partial — taxa/strains for species lookup |

### MycosoftLabs/mycosoft-mas — Backend agents + APIs

The MAS repo contains the heaviest DAO and species logic. Python/FastAPI, ~18.5 MB of Python, 180+ relevant files.

| Path | Size | What | Consumer-app relevance |
|---|---|---|---|
| `agents/myco_dao_agent.py` | 38 KB | Full DAO proposal lifecycle (draft → voting → execution), member management, treasury, voting power | Indirect — governance backend |
| `agents/token_economics_agent.py` | 27 KB | Token pools (GOVERNANCE / UTILITY / REWARD types), staking positions, reward calculations | **Direct — reward distribution logic** |
| `agents/crypto/myco_token_agent.py` | 3 KB | $MYCO balance monitoring, holder analytics, liquidity, vesting | Direct — token info |
| `agents/crypto/ows_wallet_agent.py` | 23 KB | Multi-chain wallet lifecycle (SOL/USDC/ETH/BTC), A2A transfers, 5% treasury fee | **Direct — user wallet** |
| `agents/crypto/dao_treasury_agent.py` | 3 KB | Multi-sig treasury via Solana/Jupiter/DEX | Indirect |
| `agents/crypto/x401_agent_wallet.py` | 3 KB | Autonomous agent wallets with audit trail | Infrastructure |
| `agents/mycology_knowledge_agent.py` | 108 KB | RDF knowledge graph, NER, semantic search across species/compounds/experiments/cultivation/patents | **Direct — species identification** |
| `agents/mycology_bio_agent.py` | 32 KB | Culture management, bio-data (FASTA/GFF/VCF/BAM/PDB) | Lab-only |
| `agents/ip_tokenization_agent.py` | 20 KB | IP tokenization on ETH/BTC/SOL | Indirect |
| `agents/sporebase_agent.py` | 3.7 KB | SporeBase device fleet (spore counting, VOC sensing) | Possible — sensor integration |
| `core/routers/ows_wallet_api.py` | 46 KB | Wallet API — internal + external endpoints, CEO auth for treasury | **Direct — wallet API** |
| `core/routers/mindex_species_api.py` | 25 KB | Canonical species data layer | **Direct — species lookup** |
| `core/routers/taxonomy_api.py` | 14 KB | Universal life data access (all kingdoms) | **Direct — taxonomy** |
| `core/routers/economy_api.py` | 16 KB | Charge, wallet, revenue, pricing tier endpoints | Indirect |
| `core/routers/governance_api.py` | 1 KB | Multi-stakeholder governance impact assessment | Indirect |
| `raas/` | 13 files | Rewards-as-a-Service: credit packages, Stripe + crypto payments, service catalog, API key auth | **Possible — reward infrastructure** |
| `integrations/inaturalist_client.py` | 20 KB | iNaturalist mass observation ingestion | **Direct — field observation model** |
| `integrations/biodiversity_client.py` | 6.5 KB | BOLD/EOL/CoL/ITIS/WoRMS biodiversity APIs | Direct — species cross-ref |
| `integrations/solana_client.py` | — | Solana RPC integration | Infrastructure |
| `integrations/jupiter_client.py` | — | Jupiter DEX integration | Infrastructure |
| `integrations/phantom_client.py` | — | Phantom wallet connection | **Direct — user wallet connect** |
| `ledger/` | — | In-memory + PG blockchain, IP-NFT, file ledger, proofs | Infrastructure |
| `merkle/` | — | MICA Merkleized Cognition Ledger | Infrastructure |
| `migrations/` | 40+ SQL | NatureOS, provenance, knowledge graphs, MINDEX, OWS wallets, billing, identity, SOC | Schema |

### MycosoftLabs/mindex — Species database + data zone

Python/FastAPI. 150K+ fungi species, 1.2M+ field observations, PostGIS spatial data.

| Path | What | Consumer-app relevance |
|---|---|---|
| `mindex_api/routers/mycodao_zone.py` | MYCODAO data zone — polymarket snapshots, wallet stats, signals, ingestion runs, x402 audit | Dashboard-only |
| `core.taxon` schema | 150K+ fungi taxa with kingdom, lineage, external IDs | **Direct — species database** |
| `obs.*` schema | 1.2M+ field observations with PostGIS | **Direct — observation data model** |
| `bio.*` schema | Traits, genomes, genetic sequences, compounds | Enrichment |
| ETL pipelines | 12+ sources: GBIF, iNaturalist, MycoBank, FungiDB, GenBank, etc. | Infrastructure |
| `mindex_api/routers/ledger.py` | Solana SPL mint summary, Bitcoin chain tip | Infrastructure |
| `mindex_api/routers/ip_assets.py` | IP asset tokenization bindings | Indirect |
| `migrations/0036_mycodao_mycosoft_data_zones.sql` | Creates `mycodao` schema with 8 tables | Schema |

### MycosoftLabs/website — Corporate site

Mycosoft.com corporate website. Not investigated in detail for this audit — unlikely to contain consumer-app code for MycoDAO.

## What does NOT exist anywhere

Despite 108 KB of mycology knowledge agent, 150K species, 1.2M observations, 27 KB of token economics with REWARD pools, and 46 KB of wallet APIs, **no code wires these together into a consumer collection flow**:

- **No field-collection UI** — no camera capture, no GPS tagging flow, no observation submission form
- **No species-ID pipeline** — no camera → AI → species-match consumer flow (the knowledge agent is an internal search tool, not a user-facing ID service)
- **No reward trigger** — `token_economics_agent.py` has REWARD pools and staking math, but no "user submitted observation → verified → tokens sent" flow
- **No consumer auth** — no forager signup/login separate from the Blocks dashboard
- **"MushroomGO"** is referenced in MYCODAO as a planned concept but has zero implementation

## Recommendation: Archive this repo

**Default action: archive `mycodao-app` and update its GitHub description to redirect.**

### Rationale

1. All existing MycoDAO code lives in MYCODAO + mindex + mycosoft-mas. There is nothing to move here.
2. The collect-fungi consumer app ("MushroomGO") is a product concept, not scattered code. When built, it should start from a deliberate Phase 0 decision — not from copying backend agents into a frontend repo.
3. An empty repo with a promising description creates confusion.

### Archive steps

1. Merge this PR (replaces stub README with audit redirect, adds this PLAN).
2. Update GitHub description to: `"[Archived] See MycosoftLabs/MYCODAO — the live MycoDAO product at blocks.mycodao.com"`.
3. Archive the repo via GitHub settings.

## Alternative: Repurpose for MushroomGO consumer app

If Mycosoft greenlights the field-collection app, this repo is the natural home. The backend building blocks are ready; the gap is the consumer frontend and the reward-trigger wiring.

### Phase 0 — Decision gate (before any code)
- [ ] Product decision: build MushroomGO as native mobile (React Native / Expo), PWA, or feature inside MYCODAO?
- [ ] Define MVP scope: camera ID → observation only? Or full collect → verify → reward loop?
- [ ] Token mechanics: on-chain SPL reward? Off-chain points redeemable for $MYCO? Use existing RaaS?
- [ ] Auth: extend MYCODAO Supabase auth, or standalone?
- [ ] Which MAS APIs does the app call? (`mindex_species_api`, `taxonomy_api`, `ows_wallet_api`, `token_economics_agent`)
- [ ] Which MINDEX schemas does it read? (`core.taxon`, `obs.*`)

### Phase 1 — Scaffold + species browsing
- [ ] Initialize chosen framework
- [ ] Wire species search against MAS `mindex_species_api.py` / MINDEX `core.taxon`
- [ ] Display species details (images from iNaturalist integration)
- [ ] User auth

### Phase 2 — Field collection
- [ ] Camera capture + GPS tagging
- [ ] Species suggestion (call MAS `mycology_knowledge_agent.py` semantic search)
- [ ] Observation submission (substrate, habitat, photos → MINDEX `obs.*` or new schema)
- [ ] Personal collection history

### Phase 3 — Verification + $MYCO rewards
- [ ] Community validation queue (peer review)
- [ ] Wire reward trigger: verified observation → MAS `token_economics_agent.py` REWARD pool → OWS wallet → user
- [ ] Staking / reputation system
- [ ] Testnet → mainnet

### Definition of done (v0)
- [ ] A user can photograph a fungus, get a species suggestion, and submit an observation
- [ ] Submissions are stored and visible in a personal history
- [ ] At least one reviewer can verify/reject a submission
- [ ] Verified submissions trigger a (testnet) $MYCO reward via existing MAS token economics

**Phase 0 must be completed before any code is written.** Until then, this repo should remain archived with this PLAN as the decision record.
