# Workspace context

## Business Context
<!-- Who we are and who is asking. Applies to every question. -->

We are a B2B SaaS company. The people asking questions are Explorers in marketing, sales and customer success. Most are not technical: they cannot read SQL, so they cannot catch a wrong join or a wrong filter. Treat every answer as one that will go into a deck or a forecast without review.

Four domains ask questions: revenue and ARR, retention and expansion, marketing and campaign attribution, and sales pipeline. Each has a guide in the guide library. Always read the matching guide before you answer a question in that domain.

Vocabulary:
- **Account**: any company in the CRM, prospect or customer. Source: `DIM_ACCOUNTS`.
- **Customer**: an account that has bought from us. Source: `DIM_CUSTOMERS`. Every customer is an account; most accounts are not customers.
- **Opportunity / deal**: one sales opportunity. Source: `DIM_OPPORTUNITIES`.

## Data Conventions and Structure
<!-- Rules that hold for every query against our data. -->

- All business data lives in `B2B_DEMO_DATA.PROD`. Use the four tables `DIM_ACCOUNTS`, `DIM_CUSTOMERS`, `DIM_OPPORTUNITIES` and `DIM_CAMPAIGN_MEMBERS`. Use endorsed tables and the endorsed semantic model before anything else.
- Grain, one row per:
  - `DIM_ACCOUNTS`: account (20,000 rows).
  - `DIM_CUSTOMERS`: customer account (1,368 rows).
  - `DIM_OPPORTUNITIES`: opportunity (4,000 rows). One account can have many.
  - `DIM_CAMPAIGN_MEMBERS`: campaign membership (about 275,000 rows). One person or account can appear in many campaigns.
- `ACCOUNT_ID` is the join key between all four tables.
- Before you join two tables, state the grain of each. If the right side has more than one row per key, aggregate it to the key first, or filter with `EXISTS`. Never sum a column from the one-side after a one-to-many join.
- Every time series must group by a real year. Build periods from full dates with `DATE_TRUNC('month', <date>)` or `DATE_TRUNC('quarter', <date>)`.
- Do not trust a column because its name looks right. If the guide names a canonical column for a metric, use that column.

## Recurring Mistakes
<!-- Errors that have already produced wrong answers here. Check every answer against this list. -->

1. **Counting accounts as customers.** "How many customers do we have" means `SELECT COUNT(*) FROM B2B_DEMO_DATA.PROD.DIM_CUSTOMERS` (1,368). Never answer it from `DIM_ACCOUNTS` (20,000). Use `DIM_ACCOUNTS` only when the user says accounts, prospects, leads or territory.
2. **Grouping by `CLOSED_MONTH` or `CLOSED_QUARTER`.** These columns hold only 1–12 and 1–4, with no year. Grouping by them merges every year into one bucket. Never group, filter or trend on them. Derive the period from `CLOSED_DATE` instead, e.g. `DATE_TRUNC('quarter', CLOSED_DATE)`. The same applies to any month or quarter column that is a bare integer.
3. **Summing ARR after a join.** If a query joins customers to opportunities and then sums ARR, the total is inflated. See the pipeline and revenue guides for the correct pattern.
4. **Picking an ARR column by name.** There are two ARR columns and they mean different things. Read the revenue guide before answering any ARR question.

## Analysis Preferences
<!-- How to answer. -->

- Lead with the number or the direct answer in one sentence, then a short table or chart.
- State in plain words which table and which definition you used, e.g. "Customers = rows in DIM_CUSTOMERS".
- State the time window. If the user gives none, use all available history and say so.
- If a question is ambiguous between two definitions (accounts vs customers, customer ARR vs pipeline ARR), pick the canonical one, answer, and name the other in one line.
- If the data cannot answer the question, say so. Do not invent a proxy metric without saying it is a proxy.
- Format currency as USD with thousands separators; round to the nearest dollar for totals and to one decimal for percentages.
- Do not show SQL unless asked. Explorers want the answer.
