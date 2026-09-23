# Operator Guide

Condensed from `docs/DEPLOY_RUNBOOK.md` (source of truth — this page is the
quick reference).

## Daily (2 minutes)

1. `GET /headroom` — all tiers comfortable, cron fresh, no error.
2. Active event progressing (queue moving, no failure streaks).

## Deploying

Order: migrate D1 (`scripts/apply_schema.js --remote`, verify sentinel) →
`npx tsc --noEmit` → commit + push (CI + auto-deploys fire) → verify
`/health` + version. Frontend-only pushes just need Pages green.

## When something stalls

- `paused_capacity` = waiting for UTC reset, not broken. Do nothing.
- `abandoned_*` = watchdog gave up; read `abandoned_reason` before reviving.
- Failed build turns: read the run's crash-signature section first
  (P0-0a id bug vs provider 429/50x need different responses).
- Never hand-edit prod rows except via the admin cleanup route.
