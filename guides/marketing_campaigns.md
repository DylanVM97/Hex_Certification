---
name: Marketing and campaign attribution
description: How to measure campaigns, campaign performance, MQLs, leads, lead source, campaign type, persona, campaign members, webinars, events, cohort, MQL by month or quarter, and attribution of pipeline or revenue to marketing. Use this guide when a question mentions campaigns, MQL, leads, marketing sourced, persona, attribution or which channel works best.
---

# Marketing and campaign attribution

## Source and grain
`DIM_CAMPAIGN_MEMBERS`: one row per campaign membership (about 275,000
rows). The same person or account appears once per campaign they joined, so
**a row is not a lead and not an account**.

Key columns: campaign, campaign type, source, persona, MQL qualification date,
cohort month and cohort quarter. Link to other tables on `ACCOUNT_ID`.

## Canonical metrics

| Metric | Formula (on `DIM_CAMPAIGN_MEMBERS`) |
|---|---|
| Campaign members | `COUNT(*)` |
| MQLs | `COUNT(*) WHERE MQL_DATE IS NOT NULL` |
| MQL rate | `COUNT_IF(MQL_DATE IS NOT NULL) / COUNT(*)` |
| Accounts reached | `COUNT(DISTINCT ACCOUNT_ID)` |
| MQLs per quarter | MQLs grouped by `DATE_TRUNC('quarter', MQL_DATE)` |

Use the MQL qualification date for "when did it become an MQL". Use the cohort
month and quarter only for cohort questions, and only if they include the
year; if they are bare integers, derive the period from the date instead.

## Attribution
We have no official attribution model. Default to **any-touch, account
level**:
1. Build the distinct set of `ACCOUNT_ID` per campaign (or type or source).
2. Join that set to `DIM_OPPORTUNITIES` on `ACCOUNT_ID`.
3. Report "pipeline/won ARR on accounts touched by X".

State in the answer that it is any-touch, so one deal can count for several
campaigns, and **the per-campaign values do not add up to the total**. Never
present them as a split of revenue.

## Anti-patterns
- **Joining campaign members straight to opportunities and summing ARR.**
  Each deal repeats once per membership on its account, inflating ARR many
  times over. Deduplicate to `ACCOUNT_ID` first.
- **Calling rows leads.** Count `DISTINCT ACCOUNT_ID` for accounts.
- **Adding campaign-attributed ARR across campaigns.** Any-touch double
  counts by design.
- **Grouping by cohort month alone.** Without a year, months from different
  years merge.
