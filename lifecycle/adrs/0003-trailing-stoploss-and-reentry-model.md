# ADR-0003: Trailing Stop-Loss Execution and Standardized Re-Entry Model

- **Date:** 2026-12-10
- **Status:** Accepted
- **Related Issue:** —

## Context

Comparing trailing stop-loss strategies against buy-and-hold using daily OHLCV bars requires unambiguous, deterministic simulation rules. Naive daily simulations can introduce same-day lookahead bias (updating a peak with today's high before checking today's low) or ignore overnight gap-downs where a stop order fills worse than the nominal stop price.

## Decision

We standardize the following daily-bar simulation and core metric rules in the pure Python analytics engine for `v0.1.0`:

1. **Intraday High/Low Approximation with Prior-Day Peak (Zero Lookahead Bias):**
   - All prices use Tiingo split/dividend-adjusted fields (`adjOpen`, `adjHigh`, `adjLow`, `adjClose`).
   - On trading day `t` while in position, compute the active stop threshold strictly from the prior trading day's running peak:
     `stop_price_t = running_peak_{t-1} * (1 - trail_pct)`
   - **Stop-out trigger & gap-down fill:** If `adjLow_t <= stop_price_t`, the position exits on day `t` at `fill_price = min(adjOpen_t, stop_price_t)` (capturing realistic gap-down slippage when the market opens below the stop level).
   - **End-of-day peak update:** Only if not stopped out on day `t`, update `running_peak_t = max(running_peak_{t-1}, adjHigh_t)` after day `t` closes.
2. **Three Standardized Re-Entry Modes (`v0.1.0`):**
   - `stay_in_cash`: Remain in cash (0% cash return) for the remainder of the evaluation window after the first stop-out.
   - `cooldown_fixed`: Wait **20 trading days** (~1 trading month) after exit, then re-enter at the next trading day's `adjOpen` (resetting `running_peak` from entry).
   - `sma_recovery`: Remain in cash until `adjClose` finishes above its **50-day simple moving average (`SMA_50`)**, then re-enter at the next trading day's `adjOpen`.
3. **Buy-and-Hold Baseline & Core Stock Metrics:**
   - Benchmark every simulation over the exact same lookback window against a buy-and-hold position measured on `adjClose`.
   - Compute core metrics: Total Return, CAGR, Max Drawdown & recovery duration (trading days), annualized volatility (daily std dev × √252), 14-day ATR (and ATR %), Sharpe ratio (0% risk-free rate default, configurable), Calmar ratio, and pullback-depth distribution statistics.

## Consequences

- **Positive:**
  - Eliminates lookahead bias and gap-down optimism while remaining deterministic and fast to unit-test with small synthetic OHLC fixtures.
  - Three distinct re-entry modes let the investor compare pure capital preservation (`stay_in_cash`), time-based re-entry (`cooldown_fixed`), and trend-confirmed re-entry (`sma_recovery`).
  - Plain-language formulas can be documented and hand-verified against known spreadsheets.
- **Negative / Trade-offs:**
  - Does not model transaction commissions, bid-ask spreads, or taxes (explicitly out of scope in `v0.1.0`).
  - Uses daily OHLC bars rather than tick/minute data; if a day gaps or swings wildly intraday, the prior-day peak + `adjLow` approximation assumes worst-case stop breach before new highs.
- **Follow-up Actions:**
  - Document every formula and simulation assumption in plain language (e.g., `docs/methodology.md` or `README.md`) per Definition of Done.
  - Build comprehensive `pytest` edge-case suites covering gap-down fills, same-day high/low ordering, 20-day cooldown boundaries, and `SMA_50` warm-up periods.

## Alternatives Considered

- **Option A: End-of-day `adjClose`-only triggers:** Rejected because it understates intraday stop-outs and whipsaw risk on real brokerage trailing stop orders.
- **Option B: Dual intraday + EOD simulation modes in `v0.1.0`:** Rejected to avoid doubling Gold table size and UI complexity in the MVP.
- **Option C: 2-mode re-entry (`stay_in_cash` + `cooldown_fixed` only) or `cooldown_fixed = 10` days:** Rejected because `sma_recovery` directly informs trend-aware re-entry and a 20-day (~1 month) cooldown provides clearer separation from short-term noise.
- **Option D: All 4 re-entry modes (including `rebound_pct`):** Deferred `rebound_pct` beyond `v0.1.0` to keep the parameter sweep and Power BI slicer matrix focused.
