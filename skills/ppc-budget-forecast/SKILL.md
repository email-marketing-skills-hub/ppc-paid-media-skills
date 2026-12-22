---
name: ppc-budget-forecast
description: Build low/base/high media forecasts, budget allocations, and pacing plans without changing spend.
---

# Budgeting and Forecasting

Use fictional or authorized aggregate data. Ask for missing inputs only when they would change the recommendation. This workflow prepares analysis or drafts; it does not connect an ad account, spend, publish, adjust bids, change tracking, or alter campaigns.

## Workflow

1. Record planning period, currency, spend cap, fees/tax treatment, and geo. Use mature historical cohorts where possible; label planner estimates and analogs separately.
2. For click-based forecasts, clicks = spend / CPC; conversions = clicks × CVR; CPA = spend / conversions when conversions > 0. For impression-based scenarios, impressions = 1,000 × spend / CPM; apply CTR then CVR consistently.
3. Model pessimistic, base and optimistic cases. Vary CPC/CPM, post-click rate and recent conversion lag deliberately; do not vary inputs independently when they move together. No prediction without an uncertainty range.
4. Protect a minimum viable experiment budget and a pacing reserve. Evaluate marginal, not average, CPA on additional spend; mark as unknown if you only have historical averages.

## Deliver

Scenario table with editable assumptions, learning reserve, spend ceiling and explicit no-spend recommendation. Clearly label observed inputs, assumptions and unknowns. For product-specific settings or limits, check the [official platform references](../../references/official-docs.md).
