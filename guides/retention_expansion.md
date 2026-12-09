---
name: Retention and expansion
description: How to answer questions about retention, renewals, upcoming renewals, churn, expansion, upsell, cross-sell, land and expand, customer tenure, customer cohorts and new customers by month or quarter. Use this guide when customer success, account management or renewal questions come up, or when someone asks how many customers expanded, renewed or landed.
---

# Retention and expansion

## Source
All retention and expansion metrics come from `DIM_CUSTOMERS`: one row per
customer account, key `ACCOUNT_ID`. Do not use `DIM_ACCOUNTS` to count
customers.

## Canonical metrics

| Metric | Formula (on `DIM_CUSTOMERS`) |
|---|---|
| Customers | `COUNT(*)` |
| New customers per quarter | `COUNT(*)` grouped by `DATE_TRUNC('quarter', LAND_DATE)` |
| Expanded customers | `COUNT_IF(EXPANSION_DATE IS NOT NULL)` |
| Expansion rate | `COUNT_IF(EXPANSION_DATE IS NOT NULL) / COUNT(*)` |
| Upcoming renewals | `COUNT(*) WHERE RENEWAL_DATE BETWEEN CURRENT_DATE AND DATEADD('day', 90, CURRENT_DATE)` |
| ARR up for renewal | `SUM(TOTAL_ARR)` with the same filter |
| Tenure (days) | `DATEDIFF('day', LAND_DATE, CURRENT_DATE)` |

The three lifecycle dates:
- `LAND_DATE`: first purchase. Defines the customer cohort.
- `EXPANSION_DATE`: an expansion happened. Null means no expansion.
- `RENEWAL_DATE`: the contract's renewal date. It can be in the future.

## What the data cannot answer
There is no ARR history: `TOTAL_ARR` is the current value only. Net revenue
retention, gross revenue retention and ARR churn over time **cannot be
computed** from these tables. When asked, say so in one sentence, then offer
the closest real metric (expansion rate, renewals due) and label it as a
substitute. Do not estimate NRR from opportunity ARR.

## Joins
- To `DIM_ACCOUNTS` for segment, industry or owner: `ACCOUNT_ID`,
  one-to-one, safe.
- To `DIM_OPPORTUNITIES`: one-to-many. Aggregate opportunities to
  `ACCOUNT_ID` first (see the pipeline guide).

## Cohorts
Cohort by `DATE_TRUNC('quarter', LAND_DATE)`, always with the year. Label as
`2024-Q1`, not `Q1`.

## Anti-patterns
- **Counting churned customers as accounts that aren't customers.** An
  account that never bought did not churn. Prospects are not churn.
- **Using expansion opportunities as expansion.** An open expansion
  opportunity is pipeline, not an expansion. Use `EXPANSION_DATE`.
- **Computing renewals by month number.** Group by the full
  `DATE_TRUNC('month', RENEWAL_DATE)`; month numbers alone merge years.
