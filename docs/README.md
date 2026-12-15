# Engineering documentation

| Document | What it covers |
|---|---|
| [API specification](api/openapi.yaml) | OpenAPI 3.1 description of every HTTP endpoint: request and response schemas, error contract, CORS rules and the order in which limits are checked |
| [ADR 0001: SQLite in WAL mode](adr/0001-sqlite-wal-over-postgresql.md) | Why the service uses SQLite in WAL mode instead of PostgreSQL, what that costs, and the signals that would trigger a move |
| [ADR 0002: Usage caps under concurrency](adr/0002-usage-caps-under-concurrency.md) | How rate limits and cost caps behave with several workers, why the current check-then-insert approach is acceptable, and the atomic design for strict limits |
| [Runbook: deploy and roll back](runbooks/deploy-and-rollback.md) | Step-by-step release, verification, rollback and database restore, with expected output for each step |

ADRs follow the usual format: context, options considered, decision,
consequences, and explicit revisit triggers tied to each assumption.
