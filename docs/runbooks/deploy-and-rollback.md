# Runbook: deploy, verify and roll back

**Use this when:** releasing a new version of the app, or recovering from a
bad release.
**Time needed:** about 10 minutes.
**Risk:** low. Schema changes are additive only (see "Why rollback is safe").

## Before you start

You need:

- SSH access to the server as the deploy user (key-based).
- The repository checked out on the server, with `.env` in place.
- `docker compose` v2.

Check the current state first. Do not deploy on top of an unhealthy service.

```bash
docker compose ps                        # app and autoheal should be "running"; app should be "healthy"
curl -fsS http://localhost:8000/health   # expect {"database":true,"status":"ok"}
git log -1 --oneline                     # note this commit: it is your rollback target
```

> **Production note:** production adds an override file. Wherever this
> runbook says `docker compose`, use
> `docker compose -f docker-compose.yml -f docker-compose.prod.yml` on the
> production server.

## 1. Back up the database

The database is one SQLite file in WAL mode. **Do not copy it with `cp`
while the app is running:** recent writes may still be in the `-wal` file.
Use SQLite's online backup instead, which produces a consistent copy:

```bash
mkdir -p backups
docker compose exec -T app python -c "
import sqlite3, datetime
src = sqlite3.connect('instance/app.db')
dst = sqlite3.connect(f'instance/backup-{datetime.date.today()}.db')
src.backup(dst); dst.close(); src.close()
"
mv instance/backup-*.db backups/
ls -lh backups/ | tail -1                # expect a non-empty file
```

**Stop if** the backup file is missing or empty. Do not continue the deploy.

## 2. Deploy

```bash
git fetch origin
git checkout <release-commit-or-tag>
docker compose up -d --build app
```

The entrypoint fixes volume ownership, runs `scripts/init_db.py` (creates
missing tables and adds missing nullable columns, both idempotent), then
starts gunicorn as the unprivileged `appuser`.

## 3. Verify

Run all four checks. If any of them fails, go to **Roll back**.

```bash
docker compose ps                                   # app "healthy" within ~40 s (start_period 10 s + checks every 30 s)
curl -fsS http://localhost:8000/health              # {"database":true,"status":"ok"}
docker compose logs --since 5m app | grep -iE "error|traceback|database is locked"   # expect no output
docker compose exec -T app python scripts/ask_agent.py demo-example "Do you ship to Ireland?"   # expect a normal reply
```

Then open one live demo page in a browser and send one message through the
widget. This checks CORS, the widget and the full request path together.

## Roll back

Use this when verification fails, or when errors appear after a deploy.

```bash
git checkout <previous-commit-from-before-you-start>
docker compose up -d --build app
curl -fsS http://localhost:8000/health
```

**Restore the database only if the data itself is damaged.** Restoring
loses every conversation written since the backup.

```bash
docker compose stop app
cp backups/backup-<date>.db instance/app.db
rm -f instance/app.db-wal instance/app.db-shm     # stale WAL files must not be replayed onto the restored copy
docker compose start app
```

### Why rollback is safe

- **Schema changes are additive only.** New columns are nullable and added by
  `add_missing_columns_safely`. Older code ignores columns it does not know,
  so rolling back the code does not require rolling back the schema.
- **Store configuration (`stores/*.yaml`) and secrets (`.env`) live outside
  the image** on bind mounts, so they are not changed by a code rollback.

**When rollback is not safe:** if a release ever renames, drops or changes
the type of a column, old code may fail against the new schema. Such a
release needs its own migration and rollback plan, written before deploy.

## Escalation

There is a single operator. If the service is down and rollback does not
restore `/health`:

1. Check `docker compose logs app` for the first error after start-up.
2. Check disk space with `df -h`. A full disk is the most common cause of
   SQLite write errors.
3. If the database file is corrupted, restore the latest backup (above).

## Related

- [ADR 0001: SQLite in WAL mode](../adr/0001-sqlite-wal-over-postgresql.md)
- [API specification](../api/openapi.yaml)
