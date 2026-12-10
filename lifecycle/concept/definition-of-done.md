# Concept Definition of Done

> **Lifecycle Stage:** `1. Concept` | **Status:** Draft | **Target Release:** `v0.1.0`

> **Note:** This document captures the project's initial quality bar during Stage 1 (Concept). During **Stage 2: Inception**, these criteria will be synced into `scrum/config.md` and repository workflow checks.

## Functional & Quality Bar

- [ ] Core behavior satisfies all agreed Acceptance Criteria for the story/issue.
- [ ] Financial calculations (trailing stop-loss, buy-and-hold baselines, and core stock metrics) use adjusted prices accounting for splits and dividends and are spot-checked against known examples.
- [ ] Data retrieval handles missing data, market holidays, and API errors gracefully without halting midway (partial failure tolerance).
- [ ] Retrieval errors and missing-data anomalies are logged clearly for later review and follow-up.
- [ ] Scheduled data retrieval proactively respects free-tier API rate and usage limits (no rate-limit breaches).
- [ ] Data ingestion is idempotent and avoids creating duplicate records on reruns or overlapping schedules.
- [ ] Scheduled retrieval completes unattended according to schedule without requiring manual monitoring.

## Testing & Verification

- [ ] Automated unit tests cover all core stock metric calculations and trailing stop-loss vs. buy-and-hold simulation logic.
- [ ] Automated tests using mocked/fixture data verify ingestion idempotency (no duplicates), rate-limit handling, and continue-on-error logging.
- [ ] Linter and formatter checks pass cleanly, and automated CI checks (e.g., free GitHub Actions) are green on push/PR.
- [ ] Manual dashboard smoke check verifies expected behavior across relevant granularities (sectors, ETFs, individual stocks) for UI or analytical changes.

## Documentation & Handoff

- [ ] `README.md` setup and usage instructions are updated whenever user-facing behavior or configuration changes.
- [ ] Every core stock metric and trailing stop-loss calculation formula/assumption is documented clearly in plain language for personal reference and portfolio reviewers.
- [ ] Operational notes for the data scheduler, free-tier API rate-limit budget, and inspecting/handling logged ingestion errors are kept up to date.

## Release / Deployment Readiness

- [ ] **Per story:** Changes run cleanly locally via documented commands; all secrets/API keys use environment configuration (`.env.example` updated, zero hardcoded credentials).
- [ ] **Per story:** Changes are committed cleanly referencing `#<issue>` (or merged via PR with `Closes #<issue>`), and transient workflow labels (`status:in-progress`, `status:in-review`, `blocked`) are removed when closing the issue.
- [ ] **For `v0.1.0` release:** Both the dashboard and unattended scheduled data ingestion are deployed on free-tier infrastructure, and at least 2–3 consecutive unattended scheduled ingestion runs complete without unhandled errors, rate-limit hits, or duplicate records prior to tagging `v0.1.0`.
