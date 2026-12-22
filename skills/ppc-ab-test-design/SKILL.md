---
name: ppc-ab-test-design
description: Design paid-media A/B tests, holdouts, and lift analyses with guardrails and predeclared decisions.
---

# Experiment and Incrementality Design

Use fictional or authorized aggregate data. Ask for missing inputs only when they would change the recommendation. This workflow prepares analysis or drafts; it does not connect an ad account, spend, publish, adjust bids, change tracking, or alter campaigns.

## Workflow

1. Make the hypothesis directional and tie it to a measurable unit. Specify the primary metric, minimally useful effect, guardrails, planned duration and stopping criterion before exposure.
2. Choose assignment that matches the question: eligible users, markets, or time blocks where defensible. Avoid overlap, major simultaneous changes, spillover, and post-randomization exclusions.
3. Estimate feasibility from baseline variance and conversion lag. Compare opportunity cost of holding out inventory; do not quietly switch to clicks just because conversion power is low.
4. Define outcomes: adopt, reject, inconclusive, or investigate guardrail. Keep randomization and observed attribution separate. Report uncertainty and notable implementation departures.

## Deliver

Experiment protocol, assignment plan, interpretation criteria and smallest useful follow-up. Clearly label observed inputs, assumptions and unknowns. For product-specific settings or limits, check the [official platform references](../../references/official-docs.md).
