---
name: Sales pipeline
description: How to measure pipeline, open pipeline, deals, opportunities, win rate, close rate, closed won, closed lost, loss reasons, stage, forecast, commit, deals closed by quarter, sales cycle and AE or SDR performance. Use this guide for any question about opportunities, deals, pipeline, forecast, stages or bookings, and whenever opportunities are joined to customers or accounts.
---

# Sales pipeline

## Canonical metrics (source: `DIM_OPPORTUNITIES`)

| Metric | Formula |
|---|---|
| Open opportunities | `COUNT(*) WHERE NOT IS_CLOSED` |
| Open pipeline ARR | `SUM(ARR) WHERE NOT IS_CLOSED` |
| Closed won | `COUNT(*) WHERE IS_WON` |
| Won ARR | `SUM(ARR) WHERE IS_WON` |
| Win rate | `COUNT_IF(IS_WON) / NULLIF(COUNT_IF(IS_CLOSED), 0)` |
| Sales cycle (days) | `AVG(DATEDIFF('day', CREATED_DATE, CLOSED_DATE)) WHERE IS_CLOSED` |

## Stage: which field to use
Stage exists three ways. Use each for one job only:
- **Open / closed / won**: the booleans `IS_CLOSED` and `IS_WON`. Never
  string-match `STAGE_NAME` (e.g. `LIKE '%Won%'`) for this.
- **Stage breakdowns and ordering**: `STAGE_NAME` for labels, sorted by
  `STAGE_NUMERIC`.
- **Forecast questions** (commit, best case, pipeline): `FORECAST_CATEGORY`
  only.

Funnel flags: `IS_UP_FUNNEL` (early stage), `IS_DOWN_FUNNEL` (late stage),
`IS_NURTURE` (parked, not active pipeline), `IS_PASSED_TO_SELF_SERVE`
(handed to self-serve, not sales pipeline). They overlap. Use them only when
the user names the funnel stage; never add them together.

## Time
Bucket closed deals by `DATE_TRUNC('quarter', CLOSED_DATE)` and created deals
by `DATE_TRUNC('quarter', CREATED_DATE)`. Never use `CLOSED_MONTH` or
`CLOSED_QUARTER`: they carry no year.

## Grain and joins
- One row per opportunity; many opportunities per `ACCOUNT_ID`.
- To `DIM_ACCOUNTS` (owner, segment, industry): join on `ACCOUNT_ID`.
  Many-to-one, safe.
- To `DIM_CUSTOMERS`: **fan-out risk.** Joining 1,368 customers to
  opportunities on `ACCOUNT_ID` returns 1,615 rows.

Safe pattern: aggregate opportunities to the account first.

```sql
WITH opp AS (
  SELECT ACCOUNT_ID, COUNT(*) AS opps, COUNT_IF(IS_WON) AS won
  FROM B2B_DEMO_DATA.PROD.DIM_OPPORTUNITIES GROUP BY ACCOUNT_ID)
SELECT c.ACCOUNT_ID, c.TOTAL_ARR, opp.opps, opp.won
FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS c
LEFT JOIN opp USING (ACCOUNT_ID);
```

## Anti-patterns
- **Raw customer-to-opportunity join, then `SUM(TOTAL_ARR)` or
  `COUNT(*)`.** Customers repeat once per opportunity, so ARR and customer
  counts are inflated. Pre-aggregate or use `EXISTS`.
- **Win rate over all opportunities.** Open deals are not losses. Divide by
  closed deals.
- **Defining "open" or "won" from `STAGE_NAME` or `FORECAST_CATEGORY`.**
  Labels change and categories overlap; the booleans are the definition.
