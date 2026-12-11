# ADR-0004: Gold Precomputation Grid, Liquid Clustering, and Unattended Scheduling

- **Date:** 2026-12-10
- **Status:** Accepted
- **Related Issue:** —

## Context

Because Power BI Desktop connects to Databricks Free Edition in **DirectQuery mode** (with no live Python runtime behind visuals), all lookback windows, trailing stop-loss sweeps, equity curves, and core stock metrics must be precomputed in Gold Delta tables. At the same time, storing full daily curves for every window and parameter combination across 20+ years and ~48 symbols would inflate storage and slow DirectQuery chart rendering.

## Decision

We will precompute a bounded parameter grid into Liquid-Clustered Gold tables and automate execution via Databricks Workflows:

1. **Precomputation Parameter Grid:**
   - **5 preset lookback windows:** `1Y`, `3Y`, `5Y`, `10Y`, and `Max` (all available history per symbol, each simulation starting fresh at the window start date).
   - **7 trailing stop-loss thresholds:** `5%`, `8%`, `10%`, `12%`, `15%`, `20%`, and `25%`.
   - **3 re-entry modes:** `stay_in_cash`, `cooldown_fixed`, and `sma_recovery`.
2. **Gold Table Design & Liquid Clustering:**
   - **Summary tables (`gold_stock_metrics`, `gold_stoploss_sweep_summary`, `gold_ingestion_status`):** Compact aggregated tables (~5k rows total across `<= 48` symbols × 5 windows × 21 strategy combinations) using exact daily-bar math for instant Power BI KPI cards, scatter plots, and cross-symbol comparisons.
   - **Curve table (`gold_stoploss_curves`):** Delta table with **Liquid Clustering** on `(symbol, window_label, re_entry_mode, trail_pct)`. Store **daily** equity/drawdown points for `1Y` and `3Y` windows, and **weekly (Friday close) points plus exact stop-out and re-entry event dates** for `5Y`, `10Y`, and `Max` windows so long-horizon Power BI line charts render rapidly without losing trade-event precision.
3. **Deployment & Unattended Scheduling:**
   - Gate merges on `main` with GitHub Actions CI (`ruff` + `pytest`).
   - Deploy code to Databricks Free Edition via **Databricks Asset Bundles (DABs)** or synced Git Folder, and orchestrate the Bronze → Silver → Gold pipeline via **Databricks Workflows (Jobs)** on a **weekly Saturday post-close cron schedule** using Databricks Secrets for the Tiingo token.
4. **Pre-Release Verification (`v0.1.0` DoD):**
   - Prior to tagging `v0.1.0`, temporarily configure the Databricks Job on a **daily schedule for 3 consecutive days** to prove 3 consecutive clean unattended runs (zero unhandled errors, zero rate-limit hits, zero duplicate rows in `silver_daily_prices`), then restore the weekly Saturday schedule for release.

## Consequences

- **Positive:**
  - Keeps summary queries sub-second and limits `gold_stoploss_curves` size dramatically while preserving exact daily summary math and exact stop-out/re-entry markers on every chart.
  - Liquid Clustering eliminates brittle static partition skew across varying symbol history lengths.
  - Native Databricks Workflows scheduling keeps credentials and job execution inside Databricks without needing an external cron orchestrator.
- **Negative / Trade-offs:**
  - Arbitrary custom start/end date pickers are replaced by the 5 preset lookback windows (`1Y`, `3Y`, `5Y`, `10Y`, `Max`) in `v0.1.0`.
  - Long-horizon (`5Y`/`10Y`/`Max`) curve visuals display weekly-sampled series (plus exact event dates) rather than every single trading day, though all summary metrics remain exact daily calculations.
- **Follow-up Actions:**
  - Define Gold Delta schemas (`CLUSTER BY (symbol, window_label, re_entry_mode, trail_pct)`) and Databricks Workflow job definition (`databricks.yml` or job JSON).
  - Document the 3-day pre-release verification runbook and weekly cron schedule in project ops docs.

## Alternatives Considered

- **Option A: Full daily curve rows across all 5 windows (~9M rows):** Rejected to avoid bloated Delta storage, longer batch compute, and sluggish DirectQuery chart rendering on Databricks Free Edition.
- **Option B: Precompute `Max` window only:** Rejected because trailing stop-loss outcomes depend heavily on starting regime; starting fresh at `1Y`, `3Y`, `5Y`, and `10Y` is essential for fair comparison.
- **Option C: Narrower 5-threshold × 3-window grid:** Rejected because `8%`/`12%` stops and `3Y`/`10Y` horizons are core inflection points for personal trailing stop analysis.
- **Option D: GitHub Actions external cron triggering Databricks REST API:** Rejected in favor of Databricks Workflows native cron triggers to avoid storing Databricks PATs in GitHub Actions for runtime execution.
