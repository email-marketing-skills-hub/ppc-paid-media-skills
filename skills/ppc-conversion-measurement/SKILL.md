---
name: ppc-conversion-measurement
description: Define ad conversion events, attribution, deduplication, consent, and data quality checks.
---

# Conversion Measurement Design

Use fictional or authorized aggregate data. Ask for missing inputs only when they would change the recommendation. This workflow prepares analysis or drafts; it does not connect an ad account, spend, publish, adjust bids, change tracking, or alter campaigns.

## Workflow

1. Choose a primary event that reflects value; distinguish sign-up, qualified lead, paid conversion and repeat order. Specify trigger, timestamp, value, currency, dedup key and consent requirements.
2. Document the browser, server, analytics and CRM sources. Use a stable dedup identifier for the same event when the platform supports it; compare unique completed orders against back-end records without requesting raw PII.
3. Write an attribution contract: time zone, lookback, click vs view, event-date vs interaction-date, freshness and late-arrival treatment. Do not compare high-level metrics until definitions match.
4. Plan isolated QA for multiple browsers, declined consent, single repeated event, missing values and late events. Record unhealthy event or privacy behavior as a blocker rather than suggesting production changes.

## Deliver

Tracking specification, synthetic cases, data owner, compatibility caveats and release checklist. Clearly label observed inputs, assumptions and unknowns. For product-specific settings or limits, check the [official platform references](../../references/official-docs.md).
