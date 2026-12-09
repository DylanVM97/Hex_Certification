---
name: Revenue and ARR
description: How to calculate ARR, total ARR, revenue, recurring revenue, annual recurring revenue, ARR by region, ARR by country, ARR by segment and average ARR per customer. Use this guide whenever a question mentions ARR, revenue, recurring revenue, how much we make, bookings or deal value. It decides which of the two ARR columns to use.
---

# Revenue and ARR

## The default rule
"ARR", "our ARR", "total ARR" and "revenue" mean **customer ARR**:
`SUM(DIM_CUSTOMERS.TOTAL_ARR)`. Use this unless the user asks about deals,
pipeline, bookings or a specific opportunity.

## Two ARR columns, two questions

| Metric | Formula | Source | Answers |
|---|---|---|---|
| Customer ARR (canonical) | `SUM(TOTAL_ARR)` | `DIM_CUSTOMERS` | How much recurring revenue do we have now? |
| Average ARR per customer | `AVG(TOTAL_ARR)` | `DIM_CUSTOMERS` | What is a typical customer worth? |
| Opportunity ARR | `SUM(ARR)` | `DIM_OPPORTUNITIES` | How much is in a deal, the pipeline, or was booked? |
| Won ARR (bookings) | `SUM(ARR) WHERE IS_WON` | `DIM_OPPORTUNITIES` | How much did we close? |

`DIM_OPPORTUNITIES.ARR` is the value of a deal. It includes open and lost
deals and repeats across an account's opportunities. It is not our revenue.

If the user's wording fits both ("ARR from enterprise"), answer with customer
ARR and add one line: "Won opportunity ARR for the same filter is X."

## Grain and join keys
- `DIM_CUSTOMERS`: one row per customer account. Key `ACCOUNT_ID`.
- `DIM_OPPORTUNITIES`: one row per opportunity. Many per `ACCOUNT_ID`.
- `DIM_ACCOUNTS`: one row per account. Join on `ACCOUNT_ID` for segment,
  industry or owner. One-to-one with customers, so this join is safe.
- Region, country and city are on `DIM_CUSTOMERS`. No join is needed for
  ARR by geography.

## Correct pattern for ARR with an opportunity filter
Filter, don't join:

```sql
SELECT SUM(c.TOTAL_ARR)
FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS c
WHERE EXISTS (
  SELECT 1 FROM B2B_DEMO_DATA.PROD.DIM_OPPORTUNITIES o
  WHERE o.ACCOUNT_ID = c.ACCOUNT_ID AND o.IS_WON
);
```

## Anti-patterns
- **Joining customers to opportunities, then `SUM(TOTAL_ARR)`.** An account
  with three opportunities is counted three times. The 1,368 customer rows
  become 1,615 and ARR is inflated. Use `EXISTS` or aggregate opportunities to
  `ACCOUNT_ID` first.
- **Summing `DIM_OPPORTUNITIES.ARR` to answer "what is our ARR".** That adds
  open, lost and historical deals. It answers a pipeline question.
- **Counting `DIM_ACCOUNTS` as customers when computing ARR per customer.**
  The denominator is `COUNT(*)` from `DIM_CUSTOMERS`.
- **The shipped sample project.** It joins customers to opportunities on
  `ACCOUNT_ID` and sums ARR. Do not reuse its numbers or its SQL.
