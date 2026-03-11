---
name: hot-reload-dev-server
description: Start, restart, or verify the Grafana dev server with hot reload. Use when the user asks to hot reload, run the dev server, restart development, or when code changes are not reflecting.
---

# Hot Reload Dev Server

## Quick Start

For full-stack development, run both:

1. **Backend** (terminal 1): `make run` — hot-reloads on Go changes via air
2. **Frontend** (terminal 2): `yarn start` — webpack dev server, watches frontend changes

Access at `localhost:3000`, login `admin`/`admin`.

## What Triggers Hot Reload

| Component | Command | Watches | Notes |
|-----------|---------|---------|-------|
| Backend   | `make run` | `apps/`, `conf/`, `pkg/`, `public/views/` | Excludes `_test.go`, `_gen.go`. First build ~3 min; subsequent rebuilds faster. |
| Frontend  | `yarn start` | Frontend source | First compile ~45s. Backend proxies to it. |

## When Changes Don't Reflect

1. **Backend Go changes** — Ensure `make run` (air) is running. Check terminal for rebuild messages. Wire DI changes require `make gen-go` first; air will pick up the result.
2. **Frontend changes** — Ensure `yarn start` is running. Backend proxies to the dev server; refresh the browser.
3. **Both running but stale** — Restart the relevant process. For frontend: Ctrl+C then `yarn start`. For backend: Ctrl+C then `make run`.
4. **Config/schema changes** — Run the appropriate gen command (`make gen-go`, `make gen-cue`, etc.) before expecting hot reload to apply changes.

## Order of Operations

- Start backend first, then frontend (backend proxies to frontend).
- If only testing backend API: `make run` alone is sufficient.
- If only testing frontend UI: both should run (backend serves the app shell and API).
