# sql-expert-plugin

A Claude Code plugin that provides a `sql-expert` subagent for designing,
reviewing, optimizing, and executing PostgreSQL queries — plus a bundled
`postgres` MCP server for live database access.

## What's included

| Component | Path | Purpose |
|---|---|---|
| `sql-expert` subagent | `agents/sql-expert.md` | Senior PostgreSQL specialist: schema design, query review, `EXPLAIN` analysis, safe execution |
| `use-sql-expert` skill | `skills/use-sql-expert/SKILL.md` | Routes SQL/database requests from the main thread to the `sql-expert` subagent |
| `postgres` MCP server | `.mcp.json` | Gives the subagent a live, read-only `query` tool against a real Postgres database |

## How it works

Ask for anything SQL-related — "write a query for...", "why is this query
slow", "design a schema for...", "run this against the database" — and the
`use-sql-expert` skill delegates to the `sql-expert` subagent. The subagent
inspects real schema before writing SQL, classifies mutating statements
(`INSERT`/`UPDATE`/`DELETE`/DDL) as higher-risk and requires explicit
confirmation before running them, and always shows real execution or
`EXPLAIN` output rather than asserting results it hasn't verified.

## Setting up the database connection

The bundled MCP server reads its connection string from the `DATABASE_URL`
environment variable — nothing sensitive is stored in the plugin files.

1. Set `DATABASE_URL` in your environment, e.g.:
   ```
   postgresql://user:password@host:5432/dbname
   ```
   On Windows, to persist it for future sessions:
   ```powershell
   [Environment]::SetEnvironmentVariable('DATABASE_URL', 'postgresql://user:password@host:5432/dbname', 'User')
   ```
2. Restart Claude Code so it re-reads `.mcp.json` and launches the MCP
   server with the new value (env vars are only read at process start).
3. The subagent will then have a `mcp__postgres__query` tool for read-only
   SQL against the live database, falling back to `Bash`/`psql` if the MCP
   server isn't connected.

## Safety notes

- The MCP server's `query` tool is **read-only**.
- Mutating statements and schema changes are only ever run via `Bash`/`psql`,
  and only after explicit confirmation from the requester — see the
  Constraints section in `agents/sql-expert.md`.
- Connection strings/credentials are never invented or hard-coded — only
  what's provided via `DATABASE_URL` or explicitly given by the requester.
