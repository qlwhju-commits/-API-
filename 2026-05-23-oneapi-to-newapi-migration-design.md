# OneAPI to New API Migration Design

**Date:** 2026-05-23
**Scope:** Migrate from OneAPI (`justsong/one-api`) to New API (`calciumion/new-api`) with custom branding

## Environment

- CentOS, Docker (installed via yum)
- OneAPI deployed as single `docker run` container (name: `one-api`, port: `3000`)
- SQLite database at `/home/one-api/data/one-api.db`
- Single user, no Nginx, no domain, direct IP access

## Requirements

1. Replace OneAPI with New API (QuantumNous fork)
2. Change system name from "New API" to "qwq api"
3. Change the top-left logo
4. Preserve existing data (user, channels, API keys, quotas)
5. Use port 3000 (same as before)

## Key Findings (from source code analysis)

- **SystemName**: `common/constants.go:17` — defaults to `"New API"`, stored in DB options table, settable via admin panel (Settings → System Settings)
- **Logo**: `common/constants.go:19` — defaults to `""`, stored as image URL string, rendered as `<img src={logo}>` in frontend, settable via admin panel
- **Neither has an environment variable override** — must be changed via admin panel after deployment
- **Database is fully compatible** — New API auto-detects and migrates OneAPI SQLite database on startup

## Migration Steps

1. **Backup** — Copy `one-api.db` to `one-api-backup.db`
2. **Stop old container** — `docker stop one-api && docker rm one-api`
3. **Start New API** — `docker run` with same data directory `/home/one-api/data`, port 3000
4. **Verify migration** — Check logs for `migrate success`
5. **Branding** — Login to admin panel, set SystemName = "qwq api", set Logo = custom image URL
6. **Functional test** — Verify API key, channels, model calls work

## Rollback

Stop New API container, restart old OneAPI container from backup image.

## Reference

- New API source: `D:\new-api\` (cloned from https://github.com/QuantumNous/new-api)
