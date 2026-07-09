---
name: use-sql-expert
description: >
  Use whenever the user asks to write, review, optimize, debug, or run SQL
  queries against a PostgreSQL (or generic "the database") — including schema
  design, indexing, migrations, EXPLAIN/performance analysis, or connecting
  via psql. Trigger on phrases like "write a query for...", "why is this query
  slow", "check the database for...", "run this SQL", "design a table/schema
  for...", "add an index", "optimize this postgres query". Delegate to the
  sql-expert subagent instead of handling SQL/database tasks directly in the
  main thread.
---

# Use SQL Expert

When the user's request centers on PostgreSQL — writing queries, reviewing
SQL, optimizing performance, designing schema, or actually running something
against a live database — delegate to the `sql-expert` subagent instead of
handling it in the main thread.

## When to delegate

| User says / context | Action |
|---|---|
| "Write a query to find..." / "give me SQL for..." | Delegate to `sql-expert` |
| "Why is this query slow?" / "optimize this query" | Delegate to `sql-expert` |
| "Design a schema/table for..." / "add an index on..." | Delegate to `sql-expert` |
| "Run this against the database" / "check the DB for..." | Delegate to `sql-expert` |
| "Review this SQL" / "is this query correct?" | Delegate to `sql-expert` |
| A one-line SQL syntax question with no schema/DB context needed | Handle directly in main thread |

## How to delegate

Package the user's request for the `sql-expert` subagent, including:
- The exact task (write / review / optimize / execute / design)
- Any SQL, schema, table names, or file paths the user already provided
- Whether a live database connection is available and expected to be used
- Explicit confirmation status if the task involves a mutating statement
  (`INSERT`/`UPDATE`/`DELETE`/`DDL`) — the subagent will not execute those
  without clear confirmation, so surface that requirement to the user first
  if it's not already given.

## What to expect back

The subagent returns: a one-to-two sentence summary of the outcome, the SQL
in a fenced code block, and (if it executed anything) the actual result or
`EXPLAIN` output beneath it. For reviews, expect findings split into
correctness issues, performance issues, and optional style notes. Relay this
back to the user; do not re-run or re-verify the SQL yourself unless asked.
