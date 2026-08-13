# Twenty CRM — Development Notes

## Quick Start
```bash
docker compose -f docker-compose.base44.yml up -d
```

## Architecture
- **Frontend**: Vite React app (twenty-front), port 3001 in container, mapped to host 3000
- **Backend**: NestJS server (twenty-server), port 3000 internally (not exposed to host)
- **Worker**: NestJS queue worker (twenty-server, entryFile queue-worker)
- **DB**: PostgreSQL 16
- **Cache/Queue**: Redis 7

The frontend Vite dev server proxies all API paths (graphql, auth, metadata, etc.) to the backend server — single-origin setup.

## Setup Flow
1. `install` service: runs `yarn install` (Yarn 4 via corepack)
2. `setup` service: builds dependent packages (twenty-shared, twenty-emails, twenty-ui, twenty-client-sdk, twenty-server), initializes DB schema and runs migrations
3. `server` starts NestJS with `--watch`
4. `worker` starts the queue worker with `--watch`
5. `front` starts Vite dev server with HMR

## Key Details
- Node 24 required (`.nvmrc` says 24.16.0)
- Yarn 4 workspace monorepo (packageManager in root package.json)
- NX manages the build graph; `start` targets depend on `^build` (dependencies must build first)
- The server `start` target does `rimraf dist && nest start --watch` — it builds on each restart
- Vite config reads `REACT_APP_SERVER_BASE_URL` for the API proxy target
- `VITE_HOST=0.0.0.0` + `allowedHosts: true` needed for external preview access
- `SIGN_IN_PREFILLED=true` pre-fills demo credentials on the login page
- No external secrets required for basic operation — all AI/email/OAuth features are optional

## Verification
```bash
curl http://localhost:3000/          # Frontend HTML
curl http://localhost:3000/healthz   # API health check (proxied to server)
```
