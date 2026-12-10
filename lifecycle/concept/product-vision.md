# Product Vision

> **Lifecycle Stage:** `1. Concept` | **Status:** Draft | **Target Release:** `v0.1.0` (Target Deadline: `2027-01-21` — 6 weeks from `2026-12-10`)

Capture the core problem, target user, value hypothesis, boundaries, and measurable outcomes before moving into architecture or backlog execution.

## Problem Statement

Personal investors exploring downside protection lack a clear, low-cost way to systematically compare selling strategies — specifically optimizing trailing stop-loss orders — against simply buying and holding. Without an easy way to inspect core stock metrics alongside historical performance across sectors, ETFs, and individual stocks, it is difficult to understand which metrics best inform stop-loss placement and minimize losses.

## Target User

- **Primary User:** The solo developer acting as a personal investor (with portfolio reviewers as a secondary audience evaluating the completed project).
- **Workflow:** Rely on automated, scheduled data collection (paced to free-tier API limits) to keep US market data current; compare market performance across sectors, ETFs, and individual stocks; and evaluate trailing stop-loss rules against buy-and-hold using core stock metrics that inform stop-loss decisions.

## Value Hypothesis

We believe building a free-tier, automated personal stock analysis dashboard focused on US sectors, ETFs, and individual stocks will enable the investor to compare trailing stop-loss strategies against buy-and-hold and surface core stock metrics that inform stop-loss optimization — while delivering a practical solo learning and portfolio MVP within 6 weeks.

## Non-Goals / Out of Scope

- Real-time intraday market feeds
- Options or cryptocurrency tracking/analysis
- Live trading or brokerage account integration (simulation and historical analysis only; not financial advice)
- Non-US stock markets (US stocks and ETFs only for `v0.1.0`)
- Paid data APIs or paid cloud infrastructure (use free resources wherever possible)
- Complex or exotic quantitative indicators beyond core stock metrics in the MVP

## Success Metrics

| Metric | Baseline | Target | How Measured |
| :--- | :--- | :--- | :--- |
| Automated data collection reliability | No automated pipeline | Scheduled data updates run cleanly without errors within free usage limits | Scheduled refresh logs and zero unhandled ingestion failures across test runs |
| Multi-granularity market comparison | Ad-hoc manual checks | Side-by-side performance views across sectors, ETFs, and individual US stocks | User can switch and compare across all three granularity levels in the dashboard |
| Actionable stop-loss metrics | No systematic comparison | Clear core stock metrics and trailing stop-loss vs. buy-and-hold comparisons that inform stop-loss orders | Dashboard surfaces core metrics alongside simulated outcomes for candidate stop-loss settings |
| On-time solo MVP delivery | Concept stage (`2026-12-10`) | Working `v0.1.0` MVP completed within 6 weeks (`2027-01-21`) using free resources | MVP feature checklist complete and running end-to-end with \$0 recurring cost |

## Key Constraints & Assumptions

- **Constraints:**
  - Solo developer project built for learning and portfolio experience, with low financial risk.
  - 6-week MVP deadline (`2027-01-21`).
  - Free-resource budget: data sources, scheduling, and hosting/runtime must rely on free tiers and respect free API rate/usage limits.
  - US stocks and ETFs only in `v0.1.0`; simulation-only use.
- **Assumptions:**
  - Free data sources provide reliable historical daily US stock/ETF prices and sector classifications within their free usage quotas.
  - Historical daily price data is sufficient to evaluate trailing stop-loss behavior against buy-and-hold for personal investing insights.
  - Core stock metrics derived from historical simulations provide meaningful signal for informing stop-loss orders.
