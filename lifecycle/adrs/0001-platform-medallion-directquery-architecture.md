# ADR-0001: Platform, Medallion Warehouse, and DirectQuery BI Architecture

- **Date:** 2026-12-10
- **Status:** Accepted
- **Related Issue:** —

## Context

The `v0.1.0` MVP must deliver an automated personal US stock, ETF, and sector analysis dashboard within a 6-week solo timeline (`2027-01-21`) at \$0 recurring cost. The architecture must support:
- Unattended scheduled historical daily data ingestion and stateful trailing stop-loss simulations.
- Reproducible local Python unit testing before deploying analytics logic to cloud compute.
- Interactive multi-granularity visualizations (sectors, ETFs, individual stocks) in a BI tool without maintaining a separate custom web backend.

## Decision

We will build the warehouse and analytics pipeline on **Databricks Free Edition** (Unity Catalog, Delta tables, and Serverless SQL Warehouse) using a **Medallion Architecture**, paired with **Power BI Desktop in DirectQuery mode**:

1. **Pure Python Core Package (`src/`):** Keep ingestion clients, config validation, core stock metric calculations, and stateful trailing stop-loss simulation logic in a pure Python 3.11+ package (`src/`) managed with `uv` + `pyproject.toml`. All business math runs on standard Python/pandas/numpy structures so it is 100% locally unit-testable via `pytest` and linted/formatted via `ruff` (and GitHub Actions CI on push/PR) with zero local Spark dependency.
2. **Databricks Medallion Delta Layers:**
   - **Bronze (`bronze_*`):** Raw Tiingo API daily OHLCV payloads and structured per-symbol run/error telemetry (`bronze_ingestion_log`).
   - **Silver (`silver_*`):** Cleaned, split/dividend-adjusted daily OHLCV (`silver_daily_prices`) persisted via idempotent `DELTA MERGE` on `(symbol, trade_date)`, plus the config-driven market universe (`silver_symbol_universe`).
   - **Gold (`gold_*`):** Precomputed analytics tables (`gold_stock_metrics`, `gold_stoploss_sweep_summary`, `gold_stoploss_curves`, and `gold_ingestion_status`) shaped specifically for low-latency SQL querying.
3. **Presentation Layer:** Connect **Power BI Desktop** in **DirectQuery mode** directly to the Databricks Serverless SQL Warehouse so visuals query live Gold Delta tables without manual dataset refreshes.

## Consequences

- **Positive:**
  - Keeps complex stateful trailing stop-loss math testable in fast local `pytest` suites before Databricks deployment.
  - Precomputed Gold tables and Delta `MERGE` keep warehouse logic clean, idempotent, and audit-friendly while avoiding expensive DAX/SQL simulation logic.
  - Eliminates manual Import-mode PBIX refreshes since Power BI reads directly from updated Gold Delta tables.
  - Operates at \$0 recurring infrastructure cost under Databricks Free Edition and Power BI Desktop.
- **Negative / Trade-offs:**
  - DirectQuery incurs Databricks Serverless SQL Warehouse cold-start latency and per-interaction query round-trips compared to Power BI Import mode.
  - Publishing to a cloud-hosted Power BI Service URL for external sharing is out of scope for `v0.1.0` without a paid Power BI/Fabric license; local Power BI Desktop serves the primary solo user.
  - Requires keeping local Python versions (`3.11+`) aligned with the Databricks Serverless runtime.
- **Follow-up Actions:**
  - Initialize `pyproject.toml` with `uv`, `pytest`, and `ruff`, plus a GitHub Actions CI workflow running on push/PR.
  - Define the Unity Catalog schema, Medallion table DDLs, and Databricks Serverless SQL connection instructions in `README.md`.

## Alternatives Considered

- **Option A: Python + Streamlit / Plotly Dash web app:** Rejected because the developer chose to build the warehouse on Databricks (Python + SQL) and serve the analytical UI through Power BI.
- **Option B: PySpark-native transformations for all calculations:** Rejected because stateful trailing stop-loss loops are awkward in Spark DataFrames and require heavy local Spark dependencies for unit testing.
- **Option C: Power BI Import mode or Parquet/CSV file exports:** Rejected in favor of live DirectQuery access against Gold Delta tables via Serverless SQL Warehouse.
- **Option D: Bronze + Silver only with live SQL views / DAX calculations:** Rejected because computing multi-threshold trailing stop-loss sweeps on the fly over DirectQuery would be slow and brittle.
- **Option E: dbt-core orchestration + Python ingestion:** Rejected to avoid extra tooling and deployment overhead within the 6-week solo MVP scope.
