# ADR 0002: Usage caps under concurrent workers

- **Status:** Accepted for the current scale. An atomic design is proposed below for when strict limits are needed.
- **Date:** 2026-11
- **Owner:** Lev Manzhai

## Context

Every `/api/chat` request can trigger several billed model calls. The API
enforces these limits before calling the model (`app/routes/chat.py`,
`app/usage_limits.py`):

| Limit | Scope | Default |
|---|---|---|
| Rate limit | per session and per IP | 20 user messages per 10 minutes |
| Session cap | per session | 30 user messages (configurable per store) |
| Demo caps | per demo store | 60 total, 40 per day |
| Monthly hard cap | per live store | 150% of the plan's conversation allowance |
| Order lookups | per session / per IP | 5 per session, 10 per IP per hour |

Each limit is enforced the same way: **count the existing rows, compare with
the limit, then insert the new message.** gunicorn runs 3 worker processes
against the same SQLite database ([ADR 0001](0001-sqlite-wal-over-postgresql.md)).

## Problem

Count-then-insert is a **check-then-act race**. Two requests for the same
store or session can both read a count of N−1 before either one inserts its
row. Both pass the check, and the limit is exceeded by one. With W workers
handling requests for the same key at the same moment, the overshoot is at
most W−1 messages per race window.

## Why this is acceptable today

1. **The overshoot is small and bounded.** With 3 workers it is at most 2
   extra messages per burst. The monthly cap already has 50% headroom over
   the plan.
2. **The cost of each extra message is bounded.** One turn is limited to
   4 tool round-trips (`MAX_TOOL_ITERATIONS`), 4,096 output tokens per call
   (`MAX_REPLY_TOKENS`) and a 40-second deadline (`TURN_DEADLINE_SECONDS`).
3. **The limits exist to stop abuse and runaway cost, not for billing.**
   Being one message over the limit costs a fraction of a penny.
   Conversations are not invoiced per message.
4. **Every turn records its actual token usage** on the assistant message
   row, so any overshoot is visible in monthly reports.

## Options for strict enforcement

| Option | How it works | Trade-off |
|---|---|---|
| **A. Atomic conditional update** (preferred) | Keep a counter row per key. Increment it with `UPDATE ... SET used = used + 1 WHERE key = ? AND used < ?` and check the row count: 0 means the limit is reached | One extra table; the check and the increment become a single statement |
| B. `BEGIN IMMEDIATE` around count and insert | Take SQLite's write lock before counting | Serialises every chat request for the full transaction, including the model call unless the code is restructured |
| C. In-process lock | `threading.Lock` around the check | Does not work: workers are separate processes |
| D. Redis `INCR` with TTL | Atomic counters outside the database | A new service to run, against ADR 0001's goals |

## Proposed design (option A)

1. **Reserve before the model call.** Atomically increment the counter for
   the key (session, IP window, store and day, store and month). If any
   update affects 0 rows, return the soft refusal and do not call the model.
2. **Run the agent turn** outside any database transaction, so the write
   lock is never held during the model call.
3. **Release on failure.** If the turn fails before a reply is produced,
   decrement the counters so a failed request does not use up quota.
4. **Time windows become keys.** For example `ip:203.0.113.7:2026-12-15T10:10`
   for a 10-minute bucket. Expired keys are deleted together with old
   conversations by the daily retention purge (`CONVERSATION_RETENTION_DAYS`).

**Test plan:** a concurrency test that starts N threads against a cap of K
(where K < N) on a file-backed SQLite database in WAL mode, and asserts that
exactly K requests are admitted and N−K are refused.

## Revisit triggers

Switch to option A when any of these becomes true:

- A plan promises a strict, contractual message or conversation limit.
- Monthly reports show usage above a cap by more than the worker count.
- The number of gunicorn workers or hosts increases.
