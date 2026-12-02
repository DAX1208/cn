# CampusNav - CHARUSAT Campus Pedestrian Navigation System

CampusNav is a campus pedestrian navigation system built for **CHARUSAT University (Changa)**. It provides outdoor walking turn-by-turn navigation over a planarized pedestrian graph, destination capability/verification checks, campus search & facility directory, campus events, saved places, and an Admin Governance Portal.

---

## Architecture Overview

CampusNav is structured as a TypeScript monorepo managed with pnpm workspaces:

```
xyz-main/
├── apps/
│   ├── mobile/           # Expo (~57) + React Native (React 19, TS ~6.0) — Android target
│   └── admin/            # React 18 + Vite + TypeScript (^5.8) — Admin Governance Portal
├── services/
│   └── api/              # Node.js + Express + TypeScript (^5.8) + MongoDB — REST API Gateway
│       └── src/scripts/  # GIS seeding, canonical ID migration, and admin provisioning CLI scripts
├── packages/
│   ├── shared/           # Shared types, enums, Zod DTOs, and provenance validators
│   ├── navigation/       # Pure TS planar graph & A* pedestrian pathfinder
│   └── config/           # Centralized Zod + dotenv environment loader
├── tools/
│   └── charusat-gis/     # CHARUSAT canonical GIS datasets, boundary, gates, and capability registry
├── scripts/              # GIS dataset integrity & staging verification scripts
└── docs/                 # Architecture notes, phase reports, and planning documents
```

---

## Prerequisites & Tooling Notes

- **Node.js**: `v20.0.0` or higher (verified on `v24.15.0`)
- **pnpm**: `v9.0.0` or higher via Corepack (`corepack pnpm`, verified on `12.25.1`)
- **MongoDB**: `v6.0+` running locally (`MONGO_URI` in `.env`)
- **Workspace TypeScript/React split**: Core packages, API, and Admin (`React 18`) use `typescript ^5.8.2`, while `@campusnav/mobile` intentionally tracks `react 19.2.3` and `typescript ~6.0.3` as required by Expo SDK 57.

---

## Environment Setup

1. Copy `.env.example` to `.env` in the repository root:
   ```bash
   cp .env.example .env
   ```
2. Update `MONGO_URI`, secrets, and `ADMIN_*` credentials as needed.
   - `ALLOWED_ORIGINS` in `.env.example` includes `http://localhost:5173` (Admin Vite dev), `http://localhost:4173` (Admin preview), `http://localhost:3000`, `http://localhost:19006`, and `exp://localhost:8081`.
   - `apps/admin/vite.config.ts` proxies `/api` requests in dev mode to `http://localhost:4000`.

---

## Workspace Commands

Use `corepack pnpm` if `pnpm` is not shimmed directly on your `PATH`:

```bash
# Install dependencies
corepack pnpm install

# Build all packages
corepack pnpm --recursive run build

# Typecheck all packages
corepack pnpm --recursive run typecheck

# Lint all packages
corepack pnpm --recursive run lint

# Format check
corepack pnpm run format

# Validate CHARUSAT GIS dataset integrity
node scripts/validate-phase0-gis.mjs
```

### Tests

```bash
corepack pnpm --filter @campusnav/shared test
corepack pnpm --filter @campusnav/navigation test
corepack pnpm --filter @campusnav/admin test
corepack pnpm --filter @campusnav/mobile test
corepack pnpm --filter @campusnav/api exec vitest run --fileParallelism=false --pool=threads
```

---

## Launch Development Services

- **API Gateway Server (`http://localhost:4000`):**
  ```bash
  corepack pnpm --filter @campusnav/api dev
  ```
- **Admin Governance Portal (`http://localhost:5173`):**
  ```bash
  corepack pnpm --filter @campusnav/admin dev
  ```
- **Expo Mobile Client (Android):**
  ```bash
  adb reverse tcp:4000 tcp:4000
  corepack pnpm --filter @campusnav/mobile dev
  ```
  See [apps/mobile/README.md](./apps/mobile/README.md) for Android Emulator (`10.0.2.2`) and `EXPO_PUBLIC_GOOGLE_MAPS_ANDROID_API_KEY` details.

---

## Key Product Principles

- **Outdoor Campus Navigation & Honest Capabilities:** Navigation resolves via canonical CHARUSAT GIS paths/gates and clearly distinguishes verified entrances, outdoor approach points, outer waypoints, and unroutable (`Needs review` / blocked) destinations.
- **Session & Network Resilience:** Mobile and Admin HTTP clients enforce `AbortController` request timeouts with single-flight `401` refresh-token rotation; API responses use gzip compression for large JSON payloads (`ETag`/`304` preserved).
- **Zero-Trace GPS Privacy:** Live foreground GPS coordinates stay strictly in RAM during navigation sessions and are never persisted to device SQLite history or server logs.

---

## License

Privately maintained for CHARUSAT University. All rights reserved.
