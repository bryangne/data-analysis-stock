# Stage 2: Inception & Architecture

> **Lifecycle Stage:** `2. Inception` | **Prerequisite:** Stage 1 artifacts in [lifecycle/concept/](./concept/product-vision.md) | **Tracker:** [status.md](./status.md)

Establish a just-enough technical blueprint, environment readiness, and initial MVP backlog before starting Sprint 1 (`3. Iteration`).

## System Overview & Architecture Sketch

The `v0.1.0` platform combines a locally testable **Python 3.11+** analytics and ingestion package (`src/`) with a **Databricks Free Edition** Medallion Delta warehouse (`Bronze` → `Silver` → `Gold`) and a **Power BI Desktop** frontend connected via **DirectQuery** to the Databricks Serverless SQL Warehouse. Automated weekly refreshes pull split/dividend-adjusted daily OHLCV from the **Tiingo Free Tier** REST API for a config-driven US market universe (`<= 48` symbols), enforce idempotent `DELTA MERGE` storage, precompute core stock metrics and 21 trailing stop-loss strategy combinations across 5 lookback windows, and surface ingestion health alongside multi-granularity comparisons.

```text
+--------------------+     REST (<=48 sym/run)     +-------------------------------------------+
|  Tiingo Free API   | --------------------------> |  Pure Python Core Package (src/, uv/pytest)|
| (adjOpen/High/Low/ |                             |  - Config validation & rate-limit pacing  |
|  Close, adjVolume) |                             |  - Core metrics & trailing stop simulation|
+--------------------+                             +-------------------------------------------+
                                                                         |
                                                       DABs / Git Sync + Databricks Workflows
                                                                         v
+------------------------------------------------------------------------------------------------+
|                         Databricks Free Edition (Unity Catalog + Delta)                        |
|                                                                                                |
|  [Bronze]                        [Silver]                         [Gold (Precomputed)]         |
|  - bronze_tiingo_raw       --->  - silver_daily_prices      --->  - gold_stock_metrics         |
|  - bronze_ingestion_log            (DELTA MERGE on                 - gold_stoploss_sweep_summary
|                                     symbol, trade_date)            - gold_stoploss_curves      |
|                                  - silver_symbol_universe           (Liquid Clustered)         |
|                                                                    - gold_ingestion_status     |
+------------------------------------------------------------------------------------------------+
                                                                         |
                                                        Databricks Serverless SQL Warehouse
                                                                         v
                                                    +-------------------------------------------+
                                                    |     Power BI Desktop (DirectQuery Mode)   |
                                                    |  - Sector / ETF / Stock Comparisons       |
                                                    |  - Stop-Loss Explorer & Metric Insights   |
                                                    |  - Freshness & Ingestion Error Status     |
                                                    +-------------------------------------------+
```

## Tech Stack & Key Dependencies

| Layer | Choice | Rationale / Constraints |
| :--- | :--- | :--- |
| Language / Runtime | Python 3.11+ & SQL (`uv`, `pyproject.toml`) | Matches Databricks Serverless runtime; fast dependency resolution; pure Python `src/` keeps financial math free of local Spark dependencies. |
| Market Data Provider | Tiingo Free Tier REST API | 30+ years of split/dividend-adjusted daily OHLCV; stable from cloud IPs; `<= 48` symbol cap fits comfortably inside 50 unique symbols/hr & 1,000 req/day limits. |
| Data Warehouse / Storage | Databricks Free Edition (Unity Catalog, Delta Lake) | \$0 recurring cost; Medallion layers (`Bronze`/`Silver`/`Gold`) with `DELTA MERGE` idempotency and Liquid Clustering on curve tables. |
| Analytics & Simulation | Pure Python (`pandas`, `numpy`) + Databricks SQL | Deterministic intraday OHLC trailing stop simulation (`stay_in_cash`, `cooldown_fixed`, `sma_recovery`) and core metrics; precomputed into Gold tables. |
| Dashboard / BI | Power BI Desktop (DirectQuery via Serverless SQL) | Live queries against Gold Delta tables without manual dataset refreshes; \$0 licensing for local solo analysis and portfolio demos. |
| Testing / QA / CI | `pytest`, `ruff`, GitHub Actions CI | Unit tests cover financial math, stop-loss edge cases, rate-limit pacing, and idempotency before Databricks deployment; `ruff` enforces lint & format. |
| Deployment / Orchestration | Databricks Asset Bundles (DABs) or Git Folder + Databricks Workflows + Databricks Secrets | Native weekly Saturday post-close cron schedule; Tiingo token stored in Databricks Secrets (and `.env` locally); 3-day daily test run gate prior to `v0.1.0`. |

## Environment, Tooling & CI Readiness

- [x] Repository remote connected (`origin` → `bryangne/data-analysis-stock`) and default branch (`main`) pushed
- [ ] GitHub Scrum & Lifecycle labels provisioned (`./scripts/gh-scrum-setup.sh` from `agile-manager`)
- [ ] Python project scaffolding (`pyproject.toml`, `uv`, `pytest`, `ruff`), `.env.example`, and GitHub Actions CI workflow configured
- [ ] Reproducible local dev, Databricks connection, and Power BI DirectQuery setup documented in `README.md`
- [ ] Databricks Free Edition Unity Catalog schemas, Databricks Secrets (`tiingo_api_key`), and scheduled Workflow job configured

## Architecture Decision Records (ADRs)

Record significant technical trade-offs using [0000-adr-template.md](./adrs/0000-adr-template.md).

| ADR | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| [0000](./adrs/0000-adr-template.md) | Template | Template | — |
| [0001](./adrs/0001-platform-medallion-directquery-architecture.md) | Platform, Medallion Warehouse, and DirectQuery BI Architecture | Accepted | 2026-12-10 |
| [0002](./adrs/0002-tiingo-data-provider-and-rate-limiting.md) | Tiingo Free Tier Data Provider and Rate-Limit Strategy | Accepted | 2026-12-10 |
| [0003](./adrs/0003-trailing-stoploss-and-reentry-model.md) | Trailing Stop-Loss Execution and Standardized Re-Entry Model | Accepted | 2026-12-10 |
| [0004](./adrs/0004-gold-precomputation-and-scheduling.md) | Gold Precomputation Grid, Liquid Clustering, and Unattended Scheduling | Accepted | 2026-12-10 |

## Initial Release Roadmap (`v0.1.0` MVP)

> **Note:** Granular user stories, tasks, and estimates live exclusively in **GitHub Issues** (`status:backlog` / `status:ready`), never duplicated here.

- **MVP Target (`v0.1.0`):** Deliver an unattended \$0-cost Databricks Medallion pipeline and Power BI DirectQuery dashboard by `2027-01-21` enabling comparison of US sectors, ETFs, and watchlist stocks alongside core risk/return metrics and trailing stop-loss vs. buy-and-hold simulations.
- **High-Level Capabilities:**
  1. Config-driven US market universe (`<= 48` symbols), max-history Tiingo backfill, and unattended weekly idempotent Delta ingestion with structured anomaly logging.
  2. Pure-Python core stock metrics engine and intraday-OHLC trailing stop-loss simulation engine (`5%–25%` sweep × 3 re-entry modes × 5 lookback windows) precomputed into Gold tables.
  3. Power BI DirectQuery dashboard views for sector/ETF/stock comparisons, single-symbol stop-loss exploration, cross-symbol metric-vs-optimal-stop insights, and ingestion health status.
  4. Automated CI (`ruff` + `pytest`), plain-language methodology docs, and 3 consecutive clean unattended daily test runs before switching to the weekly schedule and tagging `v0.1.0`.

## Initial Backlog Seeding Checklist

- [x] Stage 1 [definition-of-done.md](./concept/definition-of-done.md) synced into `agile-manager/scrum/config.md`
- [ ] Core MVP items (seeded from [initial-backlog.md](./concept/initial-backlog.md)) and setup chores created as GitHub Issues (`status:backlog`)
- [ ] At least 1–2 sprints worth of top-priority issues refined to `status:ready` (Estimate `<= 8` in GitHub Issues) via `scrum-backlog-grooming`
- [ ] Ready to initialize **Sprint 1** via `scrum-sprint-planning`
