# ADR-0002: Tiingo Free Tier Data Provider and Rate-Limit Strategy

- **Date:** 2026-12-10
- **Status:** Accepted
- **Related Issue:** —

## Context

The pipeline requires 10–20+ years of historical daily US equity and ETF OHLCV prices adjusted for both stock splits and dividends, plus reliable unattended weekly refreshes from Databricks cloud compute—all under a \$0 API budget. Unofficial scrapers frequently suffer HTTP 429 blocks or schema breakages from shared cloud IP ranges.

## Decision

We will use the **Tiingo Free Tier official REST API** as the sole market data provider for `v0.1.0`, paired with repo-managed universe configuration and strict rate-limit safeguards:

1. **Adjusted Historical OHLCV:** Ingest Tiingo end-of-day adjusted fields (`adjOpen`, `adjHigh`, `adjLow`, `adjClose`, `adjVolume`) for full split/dividend continuity across 10–30+ years.
2. **Config-Driven Universe Cap (`<= 48` symbols):** Maintain the 11 US sector ETFs, broad benchmarks (e.g., `SPY`, `QQQ`), and individual watchlist stocks mapped to sectors in a versioned configuration file (`BL-1`). Validate at runtime that the active universe contains at most **48 symbols** in `v0.1.0`, keeping every full weekly refresh in a single run safely below Tiingo's free-tier limits (**50 unique symbols/hour**, **500 unique symbols/month**, **1,000 requests/day**).
3. **Pacing, Fault Isolation & Idempotency:**
   - Apply proactive request pacing and exponential backoff on transient HTTP errors/429s.
   - Isolate failures per symbol (continue-on-error) so one bad or delisted ticker never halts the batch, and record per-symbol outcomes, HTTP codes, and missing-data anomalies in `bronze_ingestion_log`.
   - Persist cleaned daily bars into `silver_daily_prices` using idempotent `DELTA MERGE` keyed on `(symbol, trade_date)` so reruns or overlapping backfills never create duplicate rows.
4. **Secrets Management:** Store the Tiingo API token in **Databricks Secrets** for unattended Workflows and in local `.env` (documented in `.env.example`, gitignored) for local testing.

## Consequences

- **Positive:**
  - Official authenticated REST API is stable from Databricks cloud IPs and provides clean split/dividend-adjusted OHLC fields.
  - A `<= 48`-symbol cap guarantees weekly incremental refreshes fit inside a single 1-hour free-tier quota window without multi-hour job sleeps.
  - Structured logging and `DELTA MERGE` satisfy the Concept Definition of Done for unattended reliability and zero duplicate records.
- **Negative / Trade-offs:**
  - Expanding beyond 48 active symbols in future releases will require batched/staggered hourly ingestion or upgrading/adding a secondary provider.
  - Tiingo EOD endpoints do not supply GICS sector tags uniformly for all watchlist tickers, so sector mappings remain explicitly curated in the repo config file.
- **Follow-up Actions:**
  - Implement config schema validation enforcing the `<= 48`-symbol guardrail and sector mapping completeness.
  - Add mocked `pytest` fixtures covering HTTP 429 pacing, partial symbol failures, and `DELTA MERGE` / deduplication idempotency.

## Alternatives Considered

- **Option A: Yahoo Finance (`yfinance`):** Rejected because it is unofficial and prone to rate-limit blocks (`429`) from cloud compute IPs during unattended runs.
- **Option B: Dual-provider Tiingo primary + `yfinance` fallback in `v0.1.0`:** Rejected to avoid maintaining two ingestion adapters and price-adjustment normalization paths in a 6-week MVP.
- **Option C: Stooq CSV endpoint:** Rejected due to opaque split/dividend adjustment handling and silent throttling risks.
- **Option D: Alpha Vantage or Polygon.io free tiers:** Rejected because Alpha Vantage restricts adjusted daily endpoints / 25 req/day and Polygon free tier limits history to 2 years.
