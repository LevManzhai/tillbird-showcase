# ADR 0001: SQLite in WAL mode instead of PostgreSQL

- **Status:** Accepted
- **Date:** 2026-09
- **Owner:** Lev Manzhai

## Context

Tillbird runs as a single Docker container on one small VPS (2 vCPU), behind
Caddy. gunicorn starts **3 worker processes**, and all of them read and write
the same database: sessions, messages, tool calls, handoffs, leads and
encrypted Shopify credentials.

The workload is small and mostly I/O-bound. A typical request spends most of
its time waiting on the Anthropic and Shopify APIs, not on the database.
Writes are a few rows per chat turn.

Constraints at the time of the decision:

- One person operates the whole system, so every extra service is extra
  on-call work.
- The host has no managed database, and a second container would need its
  own backups, upgrades and monitoring.
- The data must survive container rebuilds.

## Options considered

| Option | For | Against |
|---|---|---|
| **SQLite, default rollback journal** | No extra service | Writers block readers; concurrent workers hit `database is locked` |
| **SQLite in WAL mode** (chosen) | No extra service; readers do not block the writer; backup is one file | Only one writer at a time; limited to one host |
| **PostgreSQL in a second container** | Real concurrent writes; scales past one host | Extra service to run, back up and upgrade; more than the workload needs |
| **Managed PostgreSQL** | No server to operate | Monthly cost and network latency on every query, for a few writes per turn |

## Decision

Use **SQLite in WAL mode** through SQLAlchemy, stored on a bind-mounted
volume (`./instance`).

The implementation details that make this safe with several workers:

1. **`PRAGMA journal_mode=WAL`** on every connection (`app/__init__.py`), so
   readers and one writer proceed together.
2. **`PRAGMA busy_timeout=5000`**, so a writer waits up to 5 seconds for the
   lock instead of failing at once.
3. **Schema creation runs once, before gunicorn forks.**
   `docker-entrypoint.sh` runs `scripts/init_db.py` first. Without this, each
   worker would race `CREATE TABLE` on a fresh database and all but one would
   crash. `create_all_tables_safely` remains as a fallback that tolerates the
   race.
4. **Additive migrations are idempotent.** `add_missing_columns_safely`
   checks `PRAGMA table_info` and only adds missing nullable columns, so it
   is safe to run on every start.

## Consequences

**Accepted downsides:**

- **One writer at a time.** Writes are serialised. At the current volume this
  is not measurable, but it sets a ceiling.
- **Single host.** The application cannot run on two servers against the
  same file.
- **Migrations are hand-written.** Only additive, nullable column changes are
  supported. Anything else needs a manual, reviewed migration.
- **Count-based limits are not atomic.** Rate limits and caps are checked
  with `COUNT` queries before the write. See [ADR 0002](0002-usage-caps-under-concurrency.md).

**Benefits:**

- No database service to run.
- A backup is a consistent copy of one file (see the
  [deploy and rollback runbook](../runbooks/deploy-and-rollback.md)).
- Tests run against an in-memory SQLite database with no setup.

## Assumptions and revisit triggers

Each assumption has a signal that shows it has stopped being true. Any
trigger means this decision should be reassessed.

| Assumption | Revisit trigger |
|---|---|
| Write volume stays low | `database is locked` errors appear in logs, or p95 `/api/chat` latency rises while upstream API latency does not |
| One server is enough | A second application host is needed, for capacity or for zero-downtime deploys |
| Simple, additive schema changes | A migration needs to rename, drop or change the type of a column |
| Caps can be slightly soft | A paid plan requires a strict, contractual limit (see ADR 0002) |

**Scheduled review:** whenever the plan or pricing model changes, even if no
trigger has fired.
