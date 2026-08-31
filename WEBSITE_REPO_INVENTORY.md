# MycosoftLabs/website — DAO / Token / Fungi / Reward Code Inventory

**Repo**: [MycosoftLabs/website](https://github.com/MycosoftLabs/website)
**Description**: Mycosoft.com — Environmental Intelligence Platform
**Primary Languages**: TypeScript (27MB), Python (920KB), CSS (398KB), JavaScript (504KB), PLpgSQL (133KB)
**Framework**: Next.js (App Router)

---

## Executive Summary

**No explicit MycoDAO, $MYCO token, DAO governance, token economics, or reward/staking code exists in this repo.**

GitHub code search returned **zero results** for the terms `mycodao`, `MYCO` (as a token symbol), and `dao` (as a governance construct). The repo does not contain smart contracts, tokenomics modules, DAO voting mechanisms, or reward distribution logic.

What the repo **does** contain is a large body of fungi-related scientific/environmental code, a Mycorrhizae Protocol (device telemetry, not blockchain), crypto payment verification for API key onboarding, and a SaaS billing/entitlement system (FUSARIUM Launchpad). These are potential foundations or adjacent systems for a future DAO/token integration.

---

## Category A: Fungi Collection & Species Database

These files form the scientific fungi data backbone — species catalogs, compound databases, mushroom directory, and species submission workflows.

### Frontend Pages

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/mushrooms/page.tsx` | 887 B | Frontend | Mushroom Species Database landing page; renders `MushroomDirectory` component |
| `app/species/[id]/page.tsx` | 4,711 B | Frontend | Individual species detail page; fetches from MINDEX, iNaturalist, or local mapping |
| `app/species/error.tsx` | 1,641 B | Frontend | Error boundary for species pages |
| `app/species/loading.tsx` | 1,424 B | Frontend | Loading state for species pages |
| `app/species/submit/page.tsx` | 576 B | Frontend | Species submission form page |
| `app/compounds/[id]/page.tsx` | 1,266 B | Frontend | Individual compound detail page |
| `app/compounds/page.tsx` | 786 B | Frontend | Compounds directory page |
| `app/compounds/error.tsx` | 793 B | Frontend | Error boundary for compounds |
| `app/compounds/loading.tsx` | 1,425 B | Frontend | Loading state for compounds |
| `app/compounds/not-found.tsx` | 627 B | Frontend | 404 for compounds |
| `app/science/page.tsx` | 66,492 B | Frontend | Large science portal page (likely includes fungi research content) |
| `app/science/fci/page.tsx` | 918 B | Frontend | Fungal Computer Interface science page |

### Frontend Components

| Path | Size | Type | Description |
|------|------|------|-------------|
| `components/mushrooms/mushroom-directory.tsx` | 12,677 B | Frontend | Searchable/filterable mushroom directory with category/region/cultural views |
| `components/compounds/compound-directory.tsx` | 1,280 B | Frontend | Grid display of fungal compounds with chemical properties |
| `components/species/photo-gallery.tsx` | 13,220 B | Frontend | Species photo gallery component |
| `components/species/submit-species-form.tsx` | 9,014 B | Frontend | Form for community species submissions |
| `components/science/research-ribbon.tsx` | 4,153 B | Frontend | Research navigation ribbon |
| `components/science/stub-layout.tsx` | 2,530 B | Frontend | Science section layout stub |

### Backend API Routes

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/api/species/route.ts` | 2,625 B | Backend | Species CRUD API; queries MongoDB for species data with search/filter |
| `app/api/species/[id]/` | — | Backend | Individual species by ID |
| `app/api/species/submit/route.ts` | 2,404 B | Backend | POST endpoint for community species submissions with moderation queue |
| `app/api/compounds/route.ts` | 4,451 B | Backend | Compounds API; proxies to MINDEX compounds backend |
| `app/api/compounds/species/[id]/` | — | Backend | Compounds by species |
| `app/api/compounds/simulate/route.ts` | 2,600 B | Backend | Compound simulation API |
| `app/api/growth/predict/route.ts` | 15,744 B | Backend | Mushroom growth prediction using Monod kinetics; species-specific growth parameters for oyster, shiitake, lion's mane, reishi, maitake |

### Shared Logic & Data

| Path | Size | Type | Description |
|------|------|------|-------------|
| `types/fungi.ts` | 1,293 B | Shared | TypeScript interfaces: `FungiSpecies` (taxonomy, characteristics, compounds, images, DNA data, GBIF data), `DnaData` |
| `schema/fungi.ts` | 1,769 B | Shared | Drizzle ORM schema for `fungi` and `compounds` PostgreSQL tables |
| `lib/data/species.ts` | 4,407 B | Shared | Species mapping with iNaturalist IDs, common names, compounds, search terms for key species (Lion's Mane, Cordyceps, Reishi, etc.) |
| `lib/data/compounds.ts` | 13,570 B | Shared | Comprehensive fungal compound database (Hericenone B, Ganoderic Acid, Psilocybin, Muscimol, PSK, Cordycepin, etc.) |
| `lib/data/compound-mapping.ts` | 4,768 B | Shared | Compound-to-species mapping with DOIs and biological activity |
| `lib/data/top-mushrooms-expanded.ts` | 23,066 B | Shared | Expanded mushroom catalog with regional popularity and cultural significance |
| `lib/data/top-mushrooms.ts` | 10,317 B | Shared | Core top mushrooms dataset |
| `lib/provenance.ts` | 11,211 B | Shared | JSON-LD provenance tracking (PROV-O/Schema.org) for MINDEX data; tracks data sources (GBIF, iNaturalist, Index Fungorum, MycoBank) |
| `lib/species-mapping.ts` | 4,407 B | Shared | Species ID mapping utilities |

---

## Category B: Fungi Compute / FCI (Fungal Computer Interface)

Bio-computing visualization platform for fungal electrical signal processing.

### Frontend Components

| Path | Size | Type | Description |
|------|------|------|-------------|
| `components/fungi-compute/causality-graph.tsx` | 12,240 B | Frontend | Causality graph visualization for fungal signal correlations |
| `components/fungi-compute/connection-status.tsx` | 3,778 B | Frontend | FCI device connection status display |
| `components/fungi-compute/control-panel.tsx` | 18,951 B | Frontend | Main FCI control panel |
| `components/fungi-compute/dashboard.tsx` | 9,718 B | Frontend | FCI dashboard |
| `components/fungi-compute/dashboard-minimal.tsx` | 1,550 B | Frontend | Minimal dashboard variant |
| `components/fungi-compute/dashboard-test.tsx` | 890 B | Frontend | Dashboard test page |
| `components/fungi-compute/device-map.tsx` | 721 B | Frontend | FCI device map |
| `components/fungi-compute/device-selector.tsx` | 5,675 B | Frontend | Device selection interface |
| `components/fungi-compute/earth-correlation.tsx` | 847 B | Frontend | Earth data correlation view |
| `components/fungi-compute/event-mempool.tsx` | 14,041 B | Frontend | Event mempool visualization |
| `components/fungi-compute/experiment-designer.tsx` | 7,541 B | Frontend | Experiment design interface |
| `components/fungi-compute/glass-panel.tsx` | 7,014 B | Frontend | Glass UI panel |
| `components/fungi-compute/nlm-panel.tsx` | 12,061 B | Frontend | NLM (Natural Language Model) panel |
| `components/fungi-compute/oscilloscope.tsx` | 16,435 B | Frontend | Oscilloscope for fungal electrical signals |
| `components/fungi-compute/pattern-timeline.tsx` | 1,104 B | Frontend | Pattern timeline visualization |
| `components/fungi-compute/petri-dish-link.tsx` | 1,929 B | Frontend | Link to petri dish view |
| `components/fungi-compute/sdr-filter-panel.tsx` | 5,786 B | Frontend | SDR filter configuration panel |
| `components/fungi-compute/signal-fingerprint.tsx` | 13,572 B | Frontend | Signal fingerprint visualization |
| `components/fungi-compute/spectrum-analyzer.tsx` | 16,018 B | Frontend | Frequency spectrum analyzer |
| `components/fungi-compute/spike-train-analyzer.tsx` | 24,106 B | Frontend | Spike train analysis for fungal action potentials |
| `components/fungi-compute/stft-spectrogram.tsx` | 16,801 B | Frontend | Short-time Fourier transform spectrogram |
| `components/fungi-compute/stimulation-panel.tsx` | 2,366 B | Frontend | Stimulation control panel |
| `components/fungi-compute/timeline-control.tsx` | 11,153 B | Frontend | Timeline control interface |
| `components/fungi-compute/index.ts` | 987 B | Frontend | Barrel export for fungi-compute components |

### Shared Logic

| Path | Size | Type | Description |
|------|------|------|-------------|
| `lib/fungi-compute/index.ts` | 515 B | Shared | Barrel export for fungi-compute library |
| `lib/fungi-compute/types.ts` | 11,734 B | Shared | Core types: `SignalSample`, `SpectralData`, `FCIDevice`, `SDRConfig`, filter types, probe types |
| `lib/fungi-compute/hooks.ts` | 18,254 B | Shared | React hooks: `useFCIDevices`, `useSignalStream`, `usePatternHistory`, `useSignalFingerprint`, `useNLMAnalysis`, etc. |
| `lib/fungi-compute/species-database.ts` | 20,684 B | Shared | Real fungal species electrical characteristics from peer-reviewed literature (Adamatzky 2022, Buffi 2025, etc.) |
| `lib/fungi-compute/websocket-client.ts` | 7,395 B | Shared | WebSocket client for real-time FCI signal streaming |

### Backend API Routes

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/api/bio/fci/route.ts` | 2,213 B | Backend | FCI session management; proxies to MAS orchestrator |
| `app/api/bio/fci/[id]/[action]/` | — | Backend | FCI session actions by ID |
| `app/api/bio/mycobrain/route.ts` | 2,674 B | Backend | MycoBrain bio-computer status/jobs/storage API |
| `app/api/bio/dna-storage/route.ts` | 1,999 B | Backend | DNA storage API |

---

## Category C: SporeBase (Bioaerosol Collection)

Hardware product for airborne biological particle collection.

### Files

| Path | Size | Type | Description |
|------|------|------|-------------|
| `lib/sporebase.ts` | 1,572 B | Shared | SporeBase v4 specs, pricing (Research $3,500 + $50/mo, Enterprise $6,900 + $150/mo), sample statuses, analysis types |
| `Sporebase/sporebase main.jpg` | 1,013,647 B | Asset | Product image |
| `Sporebase/sporebase main2.jpg` | 1,018,251 B | Asset | Product image |
| `app/api/spores/detections/route.ts` | 5,074 B | Backend | Spore detection API; fetches real fungal observations from iNaturalist + MycoBrain sensors; aggregates detection data with allergen levels |
| `docs/sporebase-whitepaper.md` | 41,228 B | Docs | Full SporeBase v4 whitepaper — bioaerosol collection system, engineering plan, commercialization, pricing models |

---

## Category D: MycoBrain (IoT Device Platform)

ESP32-S3 based environmental sensing devices.

### Frontend Components

| Path | Size | Type | Description |
|------|------|------|-------------|
| `components/mycobrain/device-agent-chat.tsx` | 4,561 B | Frontend | Device agent chat interface |
| `components/mycobrain/firmware-audit-badge.tsx` | 864 B | Frontend | Firmware audit status badge |
| `components/mycobrain/firmware-updater.tsx` | 14,301 B | Frontend | OTA firmware update interface |
| `components/mycobrain/mindex-integration-widget.tsx` | 5,730 B | Frontend | MINDEX data integration widget |
| `components/mycobrain/mycobrain-device-card.tsx` | 22,419 B | Frontend | Device card with sensor data display |
| `components/mycobrain/mycobrain-device-manager.tsx` | 117,656 B | Frontend | Full device management interface (largest component) |
| `components/mycobrain/mycobrain-overview-widget.tsx` | 11,928 B | Frontend | MycoBrain overview dashboard widget |

### Shared Logic

| Path | Size | Type | Description |
|------|------|------|-------------|
| `lib/mycobrain/types.ts` | 34,823 B | Shared | Comprehensive sensor library types: BME688, BMV080, LiDAR, cameras, LoRa, GPS, acoustic sensors, etc. |
| `lib/mycobrain/sensor-registry.ts` | 6,111 B | Shared | Runtime sensor detection, registration, I2C scanning |
| `lib/mycobrain/control-command.ts` | 2,756 B | Shared | Device control command types |
| `lib/mycobrain/index.ts` | 247 B | Shared | Barrel export |
| `lib/mycobrain-connector.ts` | 1,911 B | Shared | EventSource-based connector for MycoBrain SSE stream |
| `lib/mycobrain-service-url.ts` | 2,953 B | Shared | Service URL resolution |
| `hooks/use-mycobrain.ts` | 12,230 B | Shared | React hook for MycoBrain device state management |

### Backend

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/api/mycobrain/route.ts` | 15,820 B | Backend | MycoBrain API (device status, commands, events) |
| `app/api/mycobrain/devices/` | — | Backend | Device-specific routes |
| `app/api/mycobrain/events/` | — | Backend | Device event routes |
| `app/api/mycobrain/health/` | — | Backend | Health check |
| `app/api/mycobrain/ports/` | — | Backend | Port management |
| `services/mycobrain/mycobrain_service.py` | 46,239 B | Backend | Python FastAPI MycoBrain service (uvicorn) |
| `services/mycobrain/test_firmware.py` | 3,969 B | Backend | Firmware test suite |
| `services/mycobrain/README.md` | 4,271 B | Docs | MycoBrain service documentation |

---

## Category E: Mycorrhizae Protocol

Device telemetry channel/schema layer bridging MINDEX and NatureOS.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `lib/mycorrhizae-client.ts` | 3,673 B | Shared | TypeScript client for Mycorrhizae Protocol; supports SSE and WebSocket subscribe/publish on channels |
| `app/api/mycorrhizae/[[...path]]/route.ts` | 6,015 B | Backend | API proxy to Mycorrhizae service (port 8002); handles SSE streaming, channel subscribe, publish |
| `app/protocols/mycorrhizae/page.tsx` | 3,376 B | Frontend | Mycorrhizae Protocol documentation page with overview, data flow, and channel schema |
| `docs/mycorrhizae-protocol.md` | 716 B | Docs | Brief protocol notes |

---

## Category F: Crypto Payment Verification

Multi-chain (Solana, Ethereum, Base, Bitcoin) payment verification for API key onboarding.

**Note**: This is standard crypto payment verification — NOT a $MYCO token or DAO. It verifies transfers of SOL, ETH, BTC, and USDC to Mycosoft wallets.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/api/crypto/verify/route.ts` | 14,139 B | Backend | Multi-chain tx verification: Solana (SPL + native), EVM (USDC + native ETH), Bitcoin (Blockstream). On success: creates/updates profile, records payment, generates API key (`mk_...`) |
| `app/api/crypto/wallets/route.ts` | 651 B | Backend | Returns public wallet addresses (SOL, ETH, BTC) and supported networks/tokens |
| `lib/launchpad/crypto/envelope.ts` | 10,533 B | Shared | Envelope encryption (AES-256-GCM) for BYO AI provider keys in FUSARIUM Launchpad; not token-related |

### Relevant Environment Variables (from `.env.example`)

- `MYCOSOFT_SOL_WALLET` — Solana wallet for receiving payments
- `MYCOSOFT_ETH_WALLET` — Ethereum/Base wallet
- `MYCOSOFT_BTC_WALLET` — Bitcoin wallet
- `SOLANA_RPC_URL`, `ETHEREUM_RPC_URL`, `BASE_RPC_URL` — blockchain RPC endpoints

---

## Category G: Billing & Payments (Stripe + SaaS)

Standard SaaS billing infrastructure.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/billing/page.tsx` | 16,480 B | Frontend | Billing dashboard: subscription details, invoices, usage tracking, Stripe portal link |
| `app/billing/success/` | — | Frontend | Payment success page |
| `app/api/billing/route.ts` | 3,060 B | Backend | Billing API: returns subscription, invoices, upcoming invoice from Stripe |
| `app/api/billing/mrr/` | — | Backend | MRR (Monthly Recurring Revenue) tracking |
| `app/api/stripe/checkout/` | — | Backend | Stripe checkout session creation |
| `app/api/stripe/portal/` | — | Backend | Stripe customer portal |
| `app/api/stripe/webhook/` | — | Backend | Stripe webhook handler |
| `app/api/stripe/webhooks/` | — | Backend | Additional webhook routes |
| `lib/stripe/billing.ts` | 14,816 B | Shared | Stripe billing logic |
| `lib/stripe/client.ts` | 1,082 B | Shared | Stripe client initialization |
| `lib/stripe/config.ts` | 6,379 B | Shared | Stripe configuration and plan definitions |
| `lib/stripe/server.ts` | 643 B | Shared | Server-side Stripe utilities |
| `lib/stripe/index.ts` | 139 B | Shared | Barrel export |

---

## Category H: FUSARIUM Launchpad (Defense SaaS)

Enterprise SaaS product for defense/contractor compliance (CMMC). Contains entitlement, billing, and agent systems.

**Note**: Despite "launch" in the name, this is NOT a token launchpad. It's a compliance workspace product.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `lib/launchpad/catalog.ts` | 9,437 B | Shared | Product catalog: plans (Launch Pass, Core, Contractor Ops, Origin Graph, Partner Mesh Pro), SKUs, entitlements matrix, pricing |
| `lib/launchpad/entitlements.ts` | 4,294 B | Shared | Server-derived entitlements from subscription state; feature gates |
| `lib/launchpad/billing/grants.ts` | 5,194 B | Shared | Grant entitlements from Stripe events (passes, credits, advisory, plans) |
| `lib/launchpad/billing/public-checkout.ts` | 10,202 B | Shared | Public checkout flow |
| `lib/launchpad/billing/provision.ts` | 7,455 B | Shared | Tenant provisioning after payment |
| `lib/launchpad/billing/intake.ts` | 2,744 B | Shared | Intake flow |
| `lib/launchpad/api-keys.ts` | 11,504 B | Shared | Tenant API key management |
| `lib/launchpad/constants.ts` | 3,675 B | Shared | Launchpad constants |
| `lib/launchpad/glossary.ts` | 47,940 B | Shared | Defense/compliance glossary |
| `lib/launchpad/proposal-templates.ts` | 15,924 B | Shared | Government proposal templates |
| `lib/launchpad/report-builders.ts` | 39,015 B | Shared | Report generation |
| `lib/launchpad/resource-catalog.ts` | 38,231 B | Shared | Resource catalog |
| `components/launchpad/TenantGate.tsx` | 15,202 B | Frontend | Tenant authentication gate |
| `components/launchpad/entitlements.tsx` | 7,944 B | Frontend | Entitlements display UI |
| `components/launchpad/walkthrough.tsx` | 10,943 B | Frontend | Onboarding walkthrough |
| `services/launchpad-myca-harness/` | ~6KB+ | Backend | Local MYCA agent harness for defense workspaces; performs read-only probes, syncs sanitized results |

---

## Category I: Database Migrations (Supabase)

Relevant migrations that touch payment, agent, or species-adjacent schemas.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `supabase/migrations/20260316_agent_payment_pipeline.sql` | 9,305 B | Config | Adds crypto columns to `profiles` (sol_wallet, eth_wallet, btc_address, balance_cents); creates `agent_api_keys` and `agent_sessions` tables |
| `supabase/migrations/20260317_agent_platform_v3.sql` | 10,179 B | Config | Agent platform schema v3 |
| `supabase/migrations/20260307120000_supabase_operational_backbone.sql` | 18,941 B | Config | Core operational tables |
| `supabase/migrations/20260811090000_launchpad_tenancy.sql` | 13,083 B | Config | Launchpad tenant schema |
| `supabase/migrations/20260811090100_launchpad_asa.sql` | 14,713 B | Config | Launchpad ASA (Application Security Assessment) |
| `supabase/migrations/20260811090200_launchpad_billing.sql` | 5,660 B | Config | Launchpad billing schema |
| `supabase/migrations/20260812120000_launchpad_api_keys.sql` | 10,086 B | Config | Launchpad API key management schema |
| `supabase/migrations/20260812210000_launchpad_operational_backend.sql` | 25,029 B | Config | Launchpad operational backend schema |
| `drizzle/0001_oei_tables.sql` | 6,165 B | Config | OEI (Operational Environmental Intelligence) tables |

---

## Category J: MYCA (AI Assistant)

Mycosoft's AI companion. Relevant as potential DAO interaction surface.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/myca/page.tsx` | 26,423 B | Frontend | MYCA main page |
| `app/myca/layout.tsx` | 689 B | Frontend | MYCA layout |
| `app/api/myca/route.ts` | 14,054 B | Backend | MYCA API; proxies to MAS backend; includes safety filtering and local fallback answers |
| `app/api/myca/` (26+ subdirs) | — | Backend | Extensive API surface: activity, brain, capabilities, connectivity, consciousness, conversations, coordination, devices, entity-feed, grounding, intention, live-activity, nlm, nlq, query, reflection, runs, sync, thoughts, training, waypoint-verify, workflows, world |
| `components/myca/` (25+ files) | — | Frontend | MYCA UI components including MYCAChatWidget, MYCALiveActivityPanel, MYCALiveActivityChordDiagram, MYCAAbstract, MYCADataBridge, MYCAStateWidget, HandVisualization, NLMArchitecture, etc. |
| `lib/myca/` (5 files) | — | Shared | MYCA coordination: desktop-mesh-agents, entity-feed-bus, mas-coordination-proxy, scoped-mas-user, waypoint-verifier |
| `lib/myca-hooks.ts` | 2,030 B | Shared | MYCA React hooks |
| `hooks/use-myca-context.ts` | 6,514 B | Shared | MYCA context hook |

---

## Category K: DirtNet (Decentralized Edge Network)

Decentralized device network described as related to MycoBrain, Mycorrhizae Protocol, LoRa, Meshtastic.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `app/dirtnet/page.tsx` | 12,602 B | Frontend | DirtNet landing page; describes MDP, Mycorrhizae Protocol, MycoSpeak, decentralized AI/devices/inference/data, sensing systems (BlueSight, SINE, GANDHA, Spatial Sensing, Fungi Compute) |

---

## Category L: Documentation

Key docs related to fungi/mycology/protocols.

| Path | Size | Type | Description |
|------|------|------|-------------|
| `docs/sporebase-whitepaper.md` | 41,228 B | Docs | SporeBase v4 full whitepaper (engineering, commercialization, pricing) |
| `docs/FUNGAL_DATA_PIPELINE.md` | 11,211 B | Docs | Fungal-first data architecture; MINDEX + iNaturalist + GBIF + MycoBrain pipeline |
| `docs/mycorrhizae-protocol.md` | 716 B | Docs | Mycorrhizae Protocol channel schema |
| `docs/MYCOBRAIN_*.md` (7 files) | ~50KB total | Docs | MycoBrain integration guides, fixes, sensor library, widget integration |
| `docs/MUSHROOM_SIM_PLAN.md` | 7,767 B | Docs | Mushroom simulation planning |
| `docs/MYCA_*.md` (10+ files) | ~40KB total | Docs | MYCA integration, identity security, search homepage |
| `docs/launchpad/` (26 files) | ~150KB total | Docs | FUSARIUM Launchpad development handoffs, backend plans, payment flow, signatures |
| `CHANGELOG_MYCOBRAIN.md` | 1,540 B | Docs | MycoBrain changelog |

---

## What Was NOT Found

The following items were explicitly searched for and **do not exist** in this repo:

| Search Term | Result | Notes |
|------------|--------|-------|
| `mycodao` | 0 results | No DAO governance code |
| `MYCO` (as token) | 0 results | No $MYCO token implementation |
| `dao` (governance) | 0 results | No DAO voting/proposal/treasury code |
| `reward` | Rate-limited, but no visible reward systems in any explored files | No staking, farming, or reward distribution logic |
| `token` (crypto) | 0 results (search returned empty) | Env vars use "token" for API auth tokens only (MINDEX_INTERNAL_TOKEN, MAPBOX_ACCESS_TOKEN, etc.) |
| Smart contracts | Not found | No `.sol`, `.vy`, or Anchor/Hardhat/Foundry files |
| Token economics | Not found | No tokenomics, vesting, or distribution code |
| Staking/Farming | Not found | No DeFi mechanisms |
| Governance/Voting | Not found | No on-chain governance |
| NFT/Collection | Not found | No NFT minting or collection logic |

---

## Consolidation Recommendations

For bringing DAO/token/fungi-collection/reward code into this repo, the following existing infrastructure could serve as integration points:

1. **Crypto Payment System** (`app/api/crypto/`) — already handles multi-chain wallet verification; could be extended for $MYCO token transfers
2. **Supabase `profiles` table** — already has `sol_wallet`, `eth_wallet`, `btc_address`, `balance_cents`; ready for token balance tracking
3. **Species Submission System** (`app/api/species/submit/`) — could be extended with token rewards for community contributions
4. **MYCA API** (`app/api/myca/`) — could serve as the DAO interaction surface
5. **Billing/Entitlements** (`lib/launchpad/`) — entitlement derivation pattern could be adapted for token-gated access
6. **Mycorrhizae Protocol** — pub/sub channel layer could carry DAO events
7. **Provenance Library** (`lib/provenance.ts`) — JSON-LD tracking could record token-related data provenance
