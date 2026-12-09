# A1. Connection curation

The demo connection is read-only, so this is the configuration I would apply to a real client warehouse. The goal: the agent's default discovery context should contain only what ~200 Explorers in marketing, sales and customer success should reach.

## 1. The configuration

**Schema filtering: what Hex syncs.**
In the connection's schema browsing settings, I would sync only the analytics schema the business uses, e.g. `ANALYTICS.PROD`. Staging, raw and ETL scratch schemas are not synced, because nobody in the business needs them. This keeps the Data browser small, makes schema refreshes faster, and gives the agent less noise to search through.

**Exclude from AI: what the agent finds by default.**
Some tables are useful to analysts but easy for the agent to misuse, for example deprecated `*_OLD` tables, raw event logs, or intermediate tables that hold a metric under a different definition. I would keep them visible in the Data browser but mark them *Excluded for AI* at table or schema level. Child objects inherit the exclusion. The agent then leaves them out of the metadata it searches when it picks a source.

**Permissions and Sensitive marking: who can reach what, and where.**
- *Warehouse role:* the role Hex connects with gets `SELECT` only on the curated schemas. This is the real boundary.
- *Hex connection permissions:* Can query is set per connection, not per schema. So restricted data such as finance or PII goes on a separate connection, with Can query (and Can view results on Enterprise) limited to named groups.
- *Sensitive marking:* that restricted connection is marked Sensitive under Settings → Integrations. The Hex MCP server, API and CLI are not allowed to query it, and the Slack agent is set to refuse it. These surfaces have no connection picker: the agent selects automatically among the connections the user can access, and answers can end up in shared Slack channels or outside tools.

## 2. How the three differ

- **Schema filtering** decides what Hex *knows exists*.
- **Exclude from AI** decides what the agent *looks at first*.
- **Permissions and Sensitive marking** decide what anyone *can actually query*, and on which surface.

Only the third is a security control. Hex's documentation says that schema filtering is not a security feature, and that a user with warehouse access can still query a hidden table.

## 3. Verifying that a restricted schema is unreachable

I would test as a **non-Admin user in the Explorer group**, never as an Admin: an Admin can see everything, so the test would pass falsely. For each surface:

1. **Data browser:** the schema is not listed.
2. **SQL cell:** a direct `SELECT` on the table fails with a permission error.
3. **Thread:** naming or @-mentioning the table returns no data.
4. **Notebook agent:** the same test as the Thread.
5. **Hex agent in Slack:** the same question is refused.
6. **MCP, API and CLI:** a query from an authorised client with the test user's token is refused.
7. **Published app** that uses the restricted connection: results are blocked.

I would repeat the checks after the next schema refresh.

## 4. Why permissions must be checked alongside exclusion

Exclusion only changes what the agent chooses *by default*. A user can still reach an excluded table in several ways:
- naming it in a Thread or @-mentioning it
- finding it in the Data browser
- querying it in a SQL cell
- going through MCP or the API

The agent acts with the user's permissions, so permissions block both the user and the agent. Exclusion only shows that the agent won't *volunteer* the data. Permissions show that *nobody* can reach it.

The two checks are needed together. Exclusion without permissions is not safe. Permissions without exclusion leave the agent's context full of noise, which lowers answer accuracy for every Explorer.
