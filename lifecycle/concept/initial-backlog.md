# Initial Backlog (Concept Seed)

> **Lifecycle Stage:** `1. Concept` | **Status:** Draft | **Target Release:** `v0.1.0` (6-week MVP deadline: `2027-01-21`)

> **Note:** This file captures the initial Concept-stage seed backlog locally. Configuring the issue tracker (e.g., GitHub Issues + labels) and migrating these items into tracked issues happens in **Stage 2: Inception** (`agile-inception`).

## Must-Have (MVP / `v0.1.0`)

| Ref | Item / User Value | Rough Size / Notes |
| :--- | :--- | :--- |
| BL-1 | **Config-Driven US Market Universe:** Track all 11 US sector ETFs, broad benchmarks (e.g., SPY, QQQ), and a configurable watchlist of ~20–50 individual US stocks mapped to sectors. | Small / Managed via config file for `v0.1.0` |
| BL-2 | **Max-History Backfill & Idempotent Storage:** Perform initial backfill of max available daily adjusted price history (10–20+ years, accounting for splits/dividends) for all tracked symbols with deduplication so reruns never duplicate data. | Medium / Storage & API choice in Stage 2 |
| BL-3 | **Unattended Weekly Scheduled Ingestion & Rate-Limit Pacing:** Run automated weekly refreshes paced within free API limits, with continue-on-error partial failure handling and structured logging of missing data/API errors for later review. | Medium / Must run unattended without monitoring |
| BL-4 | **Core Stock Metrics Engine:** Calculate Total Return, CAGR, Max Drawdown & recovery duration, volatility (std dev & ATR), Sharpe/Calmar ratios, and pullback-depth statistics over selectable date ranges, with unit tests and plain-language formula docs. | Medium / Adjusted prices + spot-checked math |
| BL-5 | **Trailing Stop-Loss vs. Buy-and-Hold Simulation Engine:** Simulate percentage trailing stop-loss strategies against buy-and-hold, including multi-threshold parameter sweeps, stop-out/whipsaw stats, and re-entry modes (stay in cash vs. cooldown or recovery re-entry). | Large / Likely split into 2 stories in Stage 2–3 |
| BL-6 | **Sector & Market Comparison View:** Compare performance, drawdowns, and volatility across the 11 US sector ETFs and broad benchmarks over selectable date ranges, with drill-down into ETFs and individual watchlist stocks. | Medium |
| BL-7 | **Single-Symbol Stop-Loss Explorer & Sweep View:** Inspect any tracked sector ETF, benchmark, or individual stock with equity/drawdown curves, stop-out markers, side-by-side trailing stop-loss % sweep vs. buy-and-hold, and core metrics. | Large / Likely split in Stage 2–3 |
| BL-8 | **Cross-Symbol Metric-vs-Optimal-Stop-Loss Insights View:** Compare symbols' core stock metrics (volatility, ATR, max drawdown, pullback depth) against their best-performing trailing stop-loss thresholds vs. buy-and-hold to surface metrics that inform stop-loss orders. | Medium / Directly supports primary goal |
| BL-9 | **Data Freshness & Ingestion Error Log Status View:** Display a lightweight dashboard status indicator/panel showing last weekly refresh timestamp, tracked symbol coverage, and logged missing-data or API errors for offline review. | Small |
| BL-10 | **CI Quality Gate, Free-Tier Deployment & Unattended Schedule Verification:** Set up automated test/lint CI, deploy the dashboard and weekly scheduler on free-tier infrastructure using env-based secrets, and verify 2–3 consecutive clean unattended scheduled runs before tagging `v0.1.0`. | Medium / Required by DoD for `v0.1.0` |

## Should-Have (Next Slice)

| Ref | Item / User Value | Rough Size / Notes |
| :--- | :--- | :--- |
| BL-11 | **ATR-Based Trailing Stop-Loss Strategy:** Add volatility-scaled (ATR multiplier) trailing stop-loss simulation alongside percentage trailing stops. | Medium |
| BL-12 | **Trend Regime & Relative Risk Indicators:** Add 50/200-day moving-average trend regimes plus Beta and correlation vs. SPY and parent sector ETF. | Medium |
| BL-13 | **In-UI Watchlist Management:** Add/remove tracked US tickers from the dashboard UI while enforcing free-tier API budget guardrails. | Medium |
| BL-14 | **CSV / Report Export:** Export simulation results, sweep comparisons, and core metric tables for offline review or portfolio write-ups. | Small |

## Could-Have / Nice-to-Have

- Multi-stock portfolio-level trailing stop-loss simulation (equal-weight or custom weights with rebalancing)
- Rolling-window / walk-forward stop-loss robustness testing across different market eras
- Automated alert/digest notifications when weekly ingestion logs repeated symbol errors
- On-demand fetch & cache for arbitrary US tickers outside the curated watchlist

## Out of Scope / Deferred

- Real-time intraday feeds
- Options, futures, or cryptocurrency
- Live trading or brokerage integration (simulation only; not financial advice)
- Non-US stock markets
- Paid APIs, paid databases, or paid hosting
- Transaction fees, slippage, tax-lot modeling, and exotic quantitative indicators

## Open Questions for Inception

- **Free US equity/ETF data provider selection:** Which free data source best provides 10–20+ years of adjusted daily OHLCV data, sector classifications, reliable rate-limit headroom, and graceful fallback handling?
- **Free-tier stack & hosting:** Which storage format, dashboard framework, free-tier hosting platform, and cron scheduler best fit the 6-week solo timeline and \$0 budget?
- **Daily trailing stop-loss execution assumptions:** How should daily OHLC data model stop-loss triggers (e.g., adjusted close vs. intraday high/low approximation and gap-down fills)?
- **Standardized re-entry rule definitions:** Which exact cooldown and recovery re-entry rules (e.g., N-day cooldown vs. moving-average crossover vs. rebound percentage) should be standardized in `v0.1.0`?
- **Pre-release schedule verification plan:** How to prove 2–3 consecutive clean unattended scheduled runs prior to tagging `v0.1.0` when the production cadence is weekly (e.g., running a temporary daily test schedule before switching to weekly)?
