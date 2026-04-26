# Croatian Real Estate AI Agent

AI-powered real estate advisor for the Croatian market. Chat in Croatian or English, search 210,000+ property listings across 11 categories (flats, houses, land, business spaces, holiday properties, garages — both sale and rent), get mortgage calculations with real bank rates, and receive daily email alerts — all backed by live data.

**Live app:** [https://nekretnine-ai.com](https://nekretnine-ai.com/) (or `http://localhost:8080` for local dev)

---

## What It Does

- **Natural-language search** — ask for properties by city, price, area, rooms, or vibe ("sea view", "quiet neighborhood")
- **New listings** — find freshly posted properties within the last N hours
- **11 categories** — flats, houses, land, business spaces, holiday properties, garages — each available for sale and/or rent
- **Semantic search** — AI vector similarity search using pgvector embeddings
- **Market analysis** — neighborhood stats, price/m² comparisons, deal detection, price trends over time
- **Rental yield estimator** — ROI calculations based on live rental market data
- **Mortgage calculator** — monthly payment estimates using real bank rates from ZABA, PBZ, Erste, OTP, HPB, Raiffeisen, Addiko
- **Listing history** — full change log with price drops, renewals, days on market
- **Interactive map** — browse all listings geographically with filters and category toggle
- **Price trends** — historical price/m² charts by location and category
- **Email alerts** — subscribe to daily digests matching your criteria (city, price, area, rooms, category)
- **Bilingual** — Croatian by default, switch to English with one click
- **Comparables** — find similar properties by price/m² for any listing
- **Streaming chat** — real-time SSE token streaming for instant feedback
- **Data quality** — automatic detection and flagging of foreign listings (overseas properties with fake Croatian addresses)
- **LLM evaluation framework** — automated quality scoring across 43 test cases with an LLM judge
- **Admin dashboard** — listing stats, API metrics, cache management, chat session viewer, eval runner

---

## Agent Architecture

The system runs **three independent AI pipelines**, each with its own trigger:

```
                                    ┌──────────────────────────────────┐
  POST /api/chat ──────────────────►│  1. CHAT PIPELINE                │
                                    │                                  │
                                    │  orchestrator_agent (GPT-4o-mini)│
                                    │       │                          │
                                    │       ├── searchListings         │
                                    │       ├── semanticSearchListings │
                                    │       ├── getNewListings         │
                                    │       ├── getNeighborhoodStats   │
                                    │       ├── getPriceStats          │
                                    │       ├── getPriceTrend          │
                                    │       ├── getPipelineStatus      │
                                    │       ├── findDeals              │
                                    │       ├── findMotivatedSellers   │
                                    │       ├── getListingHistory      │
                                    │       ├── findComparablesByUrl   │
                                    │       ├── findComparablesByAttributes│
                                    │       ├── calculateMortgage      │
                                    │       ├── calculateAffordability │
                                    │       ├── getCurrentMortgageRates│
                                    │       ├── estimateRentalYield    │
                                    │       ├── subscribeToAlerts      │
                                    │       └── unsubscribeFromAlerts  │
                                    └──────────────────────────────────┘

                                    ┌──────────────────────────────────┐
  Daily @ 06:00 ───────────────────►│  2. MORTGAGE RATE SCRAPER        │
                                    │                                  │
                                    │  rate_scraper_agent (GPT-4o-mini)│
                                    │  ReAct loop:                     │
                                    │    → searchWeb (Tavily API)      │
                                    │    → extract rates from results  │
                                    │    → refine query if gaps found  │
                                    │    → saveRates to bank_rates DB  │
                                    └──────────────────────────────────┘

                                    ┌──────────────────────────────────┐
  Daily @ 08:00 ───────────────────►│  3. SUBSCRIPTION PIPELINE        │
  (per subscriber)                  │                                  │
                                    │  match_listings                  │
                                    │    → no matches? ─► END          │
                                    │    → matches found:              │
                                    │  compose_email (GPT-4o-mini)     │
                                    │    → Croatian narrative summary  │
                                    │  dispatch_email (Resend API)     │
                                    │    → sends digest, updates DB    │
                                    └──────────────────────────────────┘
```

### Pipeline Details

**1. Chat Pipeline** — The main user-facing agent. A single orchestrator LLM with 18 tools wired directly (no sub-agent routing). LangChain4j handles the tool-call loop internally. Memory: 10 messages per session, persisted in PostgreSQL, with old tool results compacted to 200 chars.

**2. Mortgage Rate Scraper** — A true ReAct agent that autonomously searches the web for current Croatian bank mortgage rates. It decides when to search again vs when it has enough data. Uses Tavily API for web search (~10-20 searches per run). Old rates are cleaned on each refresh; only the lowest rate per bank is shown to users.

**3. Subscription Pipeline** — A LangGraph4j state machine. For each subscriber: matches new listings against their criteria, generates a Croatian narrative summary via LLM, and dispatches the email via Resend API. Conditional edge skips compose+dispatch if no matches found.

### Mermaid Graph

The full agent architecture is visualized as an interactive Mermaid diagram at `/graph.html`:

```mermaid
flowchart TD
  subgraph CHAT[Chat Pipeline - POST /api/chat]
    direction TB
    C_START(( START ))
    C_AGENT[orchestrator_agent — GPT-4o-mini]
    C_TOOLS[Tools: searchListings, semanticSearchListings, getNewListings,
    getNeighborhoodStats, getPriceStats, getPriceTrend, getPipelineStatus,
    findDeals, findMotivatedSellers, getListingHistory,
    findComparablesByUrl, findComparablesByAttributes,
    calculateMortgage, calculateAffordability, getCurrentMortgageRates,
    estimateRentalYield, subscribeToAlerts, unsubscribeFromAlerts]
    C_END(( END ))
    C_START --> C_AGENT
    C_AGENT -->|tool call| C_TOOLS
    C_TOOLS -->|result| C_AGENT
    C_AGENT -->|final response| C_END
  end

  subgraph RATES[Mortgage Rate Scraper - Daily 06:00]
    direction TB
    R_START(( START ))
    R_AGENT[rate_scraper_agent — GPT-4o-mini ReAct loop]
    R_SEARCH[searchWeb — Tavily API]
    R_SAVE[saveRates — bank_rates table]
    R_END(( END ))
    R_START --> R_AGENT
    R_AGENT -->|search query| R_SEARCH
    R_SEARCH -->|results| R_AGENT
    R_AGENT -->|all rates collected| R_SAVE
    R_SAVE --> R_END
  end

  subgraph SUB[Subscription Pipeline - Daily 08:00]
    direction TB
    S_START(( START ))
    S_MATCH[match_listings — ListingMatchAgent]
    S_COMPOSE[compose_email — EmailComposerAgent]
    S_DISPATCH[dispatch_email — EmailDispatchAgent — Resend API]
    S_END(( END ))
    S_START --> S_MATCH
    S_MATCH -->|no matches| S_END
    S_MATCH -->|matches found| S_COMPOSE
    S_COMPOSE --> S_DISPATCH
    S_DISPATCH --> S_END
  end

  RATE_SCHED([Daily Scheduler 06:00]) --> RATES
  SCHEDULER([Daily Scheduler 08:00]) -->|per subscriber| SUB
  HTTP([POST /api/chat]) --> CHAT
```

---

## Data Flow

```
index.hr API
    ↓  (HTTP, gzip, cookie auth, Playwright auto-refresh)
IndexHrApiClient
    ↓  (ApiResponse → RawListing DTO)
IngestionService
    ↓  (per-page commits, crash-resumable)
ListingMapper  →  change detection (MD5 hash)  →  ListingSnapshot
    ↓
PostgreSQL + pgvector (listings, embeddings, snapshots)
    ↑
Tools (SearchTools, MarketTools, DealTools, MortgageTools, ...)
    ↑
LangChain4j AiServices (GPT-4o-mini, tool-call loop)
    ↑
AgentController (POST /api/chat)
    ↑
index.html (chat UI)  /  map.html (interactive map)
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Runtime | Java 21, Spring Boot 3.2.3 |
| AI / LLM | LangChain4j 0.36.0 + OpenAI GPT-4o-mini |
| Embeddings | OpenAI text-embedding-3-small (512-dim) + pgvector |
| Web search | Tavily API (mortgage rate scraper) |
| Graph engine | LangGraph4j 1.8.3 (subscription pipeline + visualization) |
| Database | PostgreSQL 16 + pgvector, Spring Data JPA, Flyway |
| Logging | Logback — human-readable (default) or JSON (`json-logging` profile) |
| Security | Spring Security (HTTP Basic Auth for admin endpoints) |
| Caching | Caffeine (local dev) / Redis (production) with per-cache TTLs |
| Monitoring | Micrometer + Prometheus (`/actuator/prometheus`), custom HealthIndicators |
| Tracing | OpenTelemetry OTLP exporter (Jaeger for local dev) |
| Email | Resend API (subscription digests) |
| Browser automation | Playwright for Java 1.44.0 (cookie refresh) |
| Build | Maven, multi-stage Docker build |
| Testing | JUnit 5 + Mockito (324 tests, ~65% instruction coverage) |
| Scheduling | Spring `@Scheduled` |

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Chat UI |
| `GET` | `/map.html` | Interactive map with filters |
| `GET` | `/trends.html` | Price trend charts by location and category |
| `GET` | `/graph.html` | Agent architecture diagram (Mermaid) |
| `GET` | `/admin.html` | Admin dashboard (requires auth) |
| `POST` | `/api/chat` | Send message to agent. Body: `{sessionId, message, lang}` |
| `GET` | `/api/chat-stream` | SSE streaming chat endpoint |
| `GET` | `/api/status` | Active listing count, sync status |
| `GET` | `/api/graph` | Raw Mermaid diagram text |
| `GET` | `/api/trends` | Price trend data (JSON) |
| `GET` | `/api/listings/map` | Map marker data with optional filters |
| `GET` | `/api/listings/map/cities` | City/neighborhood dropdown list |
| `GET` | `/api/listings/map/counties` | County dropdown list |
| `POST` | `/api/subscribe` | Create email alert subscription |
| `GET` | `/api/confirm?token=` | Confirm subscription email |
| `GET` | `/api/unsubscribe?token=` | Unsubscribe from alerts |
| `POST` | `/api/admin/trigger-sync` | Manual incremental sync |
| `POST` | `/api/admin/trigger-initial-load?fromPage=N` | Start/resume full load |
| `POST` | `/api/admin/trigger-enrich-batch` | Enrich listings with single-ad API details |
| `POST` | `/api/admin/trigger-embed-batch?limit=100` | Generate embeddings for listings |
| `POST` | `/api/admin/trigger-rate-refresh` | Manually trigger bank rate scraper |
| `POST` | `/api/admin/trigger-snapshot?recalcDays=N` | Compute/recalculate price snapshots |
| `GET` | `/api/admin/cache` | List all caches with sizes and hit/miss stats |
| `GET` | `/api/admin/cache/{name}` | Dump all entries for a single cache |
| `DELETE` | `/api/admin/cache/{name}` | Evict all entries from a single cache |
| `DELETE` | `/api/admin/cache` | Evict everything from every cache |
| `GET` | `/api/admin/api-metrics` | API call metrics |
| `GET` | `/api/admin/listing-stats` | Per-category listing counts and enrichment stats |
| `GET` | `/api/admin/snapshot-stats` | Price snapshot statistics |
| `GET` | `/api/admin/sessions` | Active chat sessions |
| `GET` | `/api/admin/sessions/{id}` | Chat history for a session |
| `POST` | `/api/admin/eval/start` | Start an evaluation run |
| `GET` | `/api/admin/eval/runs` | List evaluation runs |
| `GET` | `/api/admin/eval/runs/{id}` | Evaluation run results |

> All `/api/admin/**` endpoints require HTTP Basic Auth (`ADMIN_USER` / `ADMIN_PASSWORD`). Public endpoints (`/api/chat`, `/api/status`, `/api/trends`, etc.) remain open.

---

## Database Schema

| Table | Purpose |
|-------|---------|
| `listings` | All properties (~210k total, ~194k active across 11 categories) |
| `listing_snapshots` | Immutable change history (price drops, renewals, etc.) |
| `listing_images` | Image paths per listing |
| `listing_embeddings` | pgvector embeddings for semantic search |
| `price_snapshots` | Daily per-city/category market statistics (avg, median price/m²) |
| `sync_state` | Pipeline health, counters, per-category resume page |
| `chat_memory` | Persistent LLM memory per browser session |
| `chat_log` | Immutable audit log of all chat messages |
| `bank_rates` | Scraped mortgage rates from Croatian banks |
| `subscriptions` | Email alert subscriptions with search criteria and category filter |
| `api_metrics` | Request logging and API call metrics |
| `eval_runs` / `eval_results` | LLM evaluation framework (test runs and per-question results) |

---

## Scheduled Jobs

| Job | Schedule | Description |
|-----|----------|-------------|
| `incrementalSyncHourly` | Hourly 00:00–10:00 | One category per hour, fetches newest listings |
| `incrementalSync` | Every 30 min | Quick sync of most recent listings across all categories |
| `enrichBatch` | Every minute | Fetches single-ad API details for unenriched listings |
| `embedBatch` | Every minute | Generates pgvector embeddings for new/updated listings |
| `markInactiveListings` | Daily 03:00 | Full sweep, marks sold/removed listings inactive |
| `purgeOldSessions` | Daily 03:00 | Deletes chat memory for sessions idle >30 days |
| `takeDaily` (snapshots) | Daily 04:00 | Computes daily price/m² statistics per city and category |
| `refreshRates` | Weekly Monday 06:00 | Scrapes bank mortgage rates via Tavily + LLM |
| `sendDailyDigests` | Daily 08:00 | Sends email alerts to subscribers with matching listings |
| `runMaintenance` | Weekly Sunday 02:00 | Cleans up stale embeddings for inactive listings |

---

## Quick Start

### 1. Get credentials

| Credential | Where |
|------------|-------|
| **OpenAI API key** | https://platform.openai.com |
| **Tavily API key** | https://tavily.com (free tier: 1000 searches/month) |
| **index.hr cookie** | DevTools (F12) → Network → filter `aditem` → copy `cookie` header |
| **Resend API key** | https://resend.com (for email alerts) |

### 2. Configure

```bash
cp .env.example .env
# Fill in: OPENAI_API_KEY, TAVILY_API_KEY, INDEXHR_COOKIE, RESEND_API_KEY
```

### 3. Run

```bash
docker-compose up --build
```

First startup will:
- Start PostgreSQL with pgvector and run Flyway migrations
- Build the Spring Boot app
- Begin loading all ~210,000 listings across 11 categories (takes several hours at polite rate)

### Access Points

| URL | What |
|-----|------|
| http://localhost:8080 | Chat UI |
| http://localhost:8080/map.html | Interactive map |
| http://localhost:8080/trends.html | Price trend charts |
| http://localhost:8080/graph.html | Agent architecture diagram |
| http://localhost:8080/admin.html | Admin dashboard |
| http://localhost:8888 | Adminer DB browser (server: `postgres`, user/pass: `realestate`) |

### Skip initial load (fast testing)

```bash
SKIP_INITIAL_LOAD=true docker-compose up --build
```

### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `OPENAI_API_KEY` | OpenAI API key (chat + embeddings) | required |
| `OPENAI_CHAT_MODEL` | Chat model override | `gpt-4o-mini` |
| `TAVILY_API_KEY` | Tavily web search (rate scraper) | optional |
| `RESEND_API_KEY` | Email delivery for alerts | optional |
| `INDEXHR_COOKIE` | index.hr session cookie | required for sync |
| `SKIP_INITIAL_LOAD` | Skip full load on boot | `true` |
| `MORTGAGE_RATES_ENABLED` | Enable/disable rate scraper | `true` |
| `ADMIN_USER` | Admin username for `/api/admin/**` | `admin` |
| `ADMIN_PASSWORD` | Admin password for `/api/admin/**` | required |
| `CACHE_TYPE` | Cache backend: `caffeine` (local), `redis` (prod), `none` (CI) | `caffeine` |
| `REDIS_URL` | Redis connection URL (Railway provides automatically) | — |
| `TRACING_SAMPLING_PROBABILITY` | OpenTelemetry sampling rate (0.0–1.0) | `0.0` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OTLP collector endpoint | `http://localhost:4318/v1/traces` |
| `JAVA_TOOL_OPTIONS` | JVM flags (configurable without rebuild) | `-Xms256m -Xmx512m` |
| `SPRING_PROFILES_ACTIVE` | Activate profiles (e.g. `json-logging` for JSON logs) | — |
| `PLAYWRIGHT_CHROMIUM_PATH` | System Chromium path | `/usr/bin/chromium` |
| `DB_HOST` / `DB_PORT` / `DB_NAME` / `DB_USER` / `DB_PASS` | PostgreSQL connection | `localhost:5432/realestate` |

---

## Example Questions

- "Pronadi stan u Zagrebu do 150.000 eura" (Find a flat in Zagreb under 150k)
- "Stanovi s pogledom na more u Splitu" (Sea view flats in Split)
- "Koje su prosjecne cijene po m2 u Rijeci?" (Average price/m² in Rijeka)
- "Pronadi povoljne stanove u Maksimiru ispod prosjeka 15%" (Deals in Maksimir)
- "Izracunaj kredit za stan od 200.000 eura" (Calculate mortgage for 200k)
- "Koje su kamatne stope banaka?" (What are current bank rates?)
- "Stanovi za najam u Zagrebu do 500 eura" (Rental flats in Zagreb under €500)
- "Kuće na prodaju u Istri" (Houses for sale in Istria)
- "Garaže za najam u Zagrebu" (Garages for rent in Zagreb)
- "Koliki je prinos od najma u Splitu?" (What's the rental yield in Split?)
- "Pretplati me na kuće u Zadru do 200.000 eura" (Subscribe to house alerts)
- "Find 2-bedroom flats in Dubrovnik under 200,000 EUR" (English works too)

---

## Health Checks

Spring Boot Actuator exposes `/actuator/health` with two custom indicators:

- **indexHr** — HEAD request to the index.hr API (checks external connectivity)
- **llmApi** — verifies at least one LLM API key is configured (Anthropic or OpenAI)

```bash
curl http://localhost:8080/actuator/health
```

---

## Monitoring (Prometheus)

Custom Micrometer metrics at `/actuator/prometheus`:

| Metric | Type | Description |
|--------|------|-------------|
| `chat_request_duration_seconds` | Timer (p50/p95/p99) | Chat endpoint latency |
| `sync_duration_seconds` | Timer | Incremental sync duration |
| `chat_errors_total` | Counter | Chat endpoint errors |
| `sync_errors_total` | Counter | Sync errors |
| `chat_active_requests` | Gauge | In-flight chat requests |

HTTP access log (`RequestLoggingFilter`) logs every request as `METHOD /uri STATUS durationMs`.

---

## Structured Logging

Default: human-readable console output. For JSON structured logging (ELK, CloudWatch):

```bash
SPRING_PROFILES_ACTIVE=json-logging docker-compose up
```

---

## Production Profile

Activate with `SPRING_PROFILES_ACTIVE=prod` for stricter defaults:

- Locked CORS (no wildcard — set `CORS_ALLOWED_ORIGINS` explicitly)
- `show-sql: false`, `open-in-view: false`
- Root logging: WARN (app code stays INFO)
- Graceful shutdown with 30s drain timeout

Combine profiles: `SPRING_PROFILES_ACTIVE=prod,json-logging`

---

## Caching

Tool results are cached to reduce database load and LLM latency. Backend is controlled by `CACHE_TYPE`:

| Mode | Use case | Notes |
|------|----------|-------|
| `caffeine` | Local dev (default) | In-memory, per-cache TTLs, introspectable via `/api/admin/cache` |
| `redis` | Production (optional) | Spring Data Redis, requires `REDIS_URL` |
| `none` | CI / tests | No-op cache manager, zero dependencies |

Per-cache TTLs:

| Cache | TTL | What it caches |
|-------|-----|----------------|
| `priceStats` | 6h | Avg/median price/m² from daily snapshots |
| `neighborhoodStats` | 1h | Live aggregate stats per location |
| `priceTrend` | 6h | Bucketed price/m² time series |
| `pipelineStatus` | 60s | DB counts and sync timestamps |
| `bankRates` | 24h | Scraped mortgage rates (evicted on refresh) |
| `rentalYield` | 1h | Rental yield calculations |

Cache errors are logged and swallowed — a Redis outage never takes down the app.

---

## Distributed Tracing

OpenTelemetry OTLP exporter is built in. Local dev uses Jaeger (included in `docker-compose.yml`):

```bash
# Enable tracing (default: 0% sampling)
TRACING_SAMPLING_PROBABILITY=1.0 docker-compose up

# View traces
open http://localhost:16686   # Jaeger UI
```

AspectJ CTW weaves tracing spans into every `@Tool` method automatically — no Spring AOP proxies needed.

---

## LLM Evaluation Framework

Automated quality testing with 43 test cases across 11 categories (search, semantic search, market analysis, deals, listing details, mortgage, rental yield, language, identity, subscriptions, multi-tool). Each eval run:

1. Sends each test question to the orchestrator agent (fresh session per question)
2. Records actual tool calls via AspectJ-based `ToolCallRecorder`
3. Computes **tool score** (Jaccard similarity of expected vs actual tools, scaled 1–5)
4. Computes **keyword coverage** (presence of expected keywords in response, scaled 1–5)
5. Calls an **LLM judge** (GPT-4o-mini with `response_format=json_object`) that scores accuracy, completeness, relevance, and language (each 1–5)

Run evals from the admin dashboard or via `POST /api/admin/eval/start`. Results are stored in `eval_runs` / `eval_results` tables and viewable at `/admin.html`.

Test cases are defined in `src/main/resources/eval/test-cases.jsonl`.

---

## Deployment

The app is self-hosted on **Hetzner Cloud** (cax31 ARM, 4 vCPU, 8GB RAM, Nuremberg).

- **Custom domain**: [nekretnine-ai.com](https://nekretnine-ai.com)
- **Docker**: multi-stage build (Alpine compile → Debian runtime with Playwright Chromium)
- **Services**: PostgreSQL 16 + pgvector, app container, Caddy (reverse proxy + auto-SSL)
- **Cache**: Caffeine (in-memory) — no Redis required
- **Profiles**: `prod` for production
- **Infrastructure as Code**: Terraform (`hetzner/main.tf`)

### Deploy

```bash
# First-time server setup (installs Docker, copies compose + Caddyfile)
sh hetzner/setup.sh

# Copy secrets to server
scp -i hetzner/ssh_key hetzner/.env root@<SERVER_IP>:/app/.env

# Deploy (syncs source, builds on server, starts all services)
sh hetzner/deploy.sh
```

Secrets (`OPENAI_API_KEY`, `TAVILY_API_KEY`, `RESEND_API_KEY`, `INDEXHR_COOKIE`, `ADMIN_PASSWORD`, etc.) are configured in `hetzner/.env` (not checked into git). See `hetzner/.env.example` for the full list.

---

## Cookie Rotation

The index.hr session cookie expires periodically. When this happens:
- The app auto-refreshes via Playwright headless Chromium
- If auto-refresh fails, sync pauses until you update the cookie manually

To update without restarting:
1. Get a fresh cookie from DevTools
2. Update `INDEXHR_COOKIE` in `.env`
3. `docker-compose up -d` (restarts only the app container)
