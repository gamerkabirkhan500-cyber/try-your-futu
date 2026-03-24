# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)
- **AI**: OpenAI via Replit AI Integrations (gpt-5.2)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── try-your-future/    # React Vite frontend (main app)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── tsconfig.json
└── package.json
```

## Application: Try Your Future

An AI-powered life simulation app for students and young people. Features:

- **Onboarding**: Multi-step form collecting name, goals, lifestyle paths, daily habits
- **Dashboard**: Life area scores (Studies/Fitness/Money/Mindset), streaks, daily missions, reality checks
- **Future Simulation**: AI-generated stories for 30 days / 90 days / 1 year time horizons
- **Two-Life Comparison**: Side-by-side good vs bad habits outcomes
- **Experiment Mode**: What-if simulations ("What if I study 2 hours daily?")
- **Daily Check-in**: Streak tracking with motivational feedback
- **Future Scores**: Discipline, Consistency, and Success Probability scores

## Database Schema

- `user_profile` — Name, goals, paths, daily habit baselines
- `habits` — Daily habit logs (study hours, screen time, sleep, exercise, mood)
- `streak` — Current/longest streak, overall progress, last check-in
- `check_in_log` — Daily check-in history with mission completions

## API Endpoints (all under /api)

- `GET/POST /api/user/profile` — User profile (onboarding)
- `POST /api/simulation/story` — AI future story generation
- `POST /api/simulation/comparison` — Two-life comparison
- `POST /api/simulation/experiment` — What-if experiment
- `GET /api/simulation/scores` — Future scores based on habits
- `GET /api/missions/today` — Today's daily missions
- `POST /api/missions/check-in` — Daily alignment check-in
- `GET /api/missions/streak` — Streak data
- `GET/POST /api/habits` — Habit history and logging

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json` which sets `composite: true`. The root `tsconfig.json` lists all packages as project references. This means:

- **Always typecheck from the root** — run `pnpm run typecheck` (which runs `tsc --build --emitDeclarationOnly`). This builds the full dependency graph so that cross-package imports resolve correctly.
- **`emitDeclarationOnly`** — we only emit `.d.ts` files during typecheck; actual JS bundling is handled by esbuild/tsx/vite...etc, not `tsc`.
- **Project references** — when package A depends on package B, A's `tsconfig.json` must list B in its `references` array. `tsc --build` uses this to determine build order and skip up-to-date packages.

## Root Scripts

- `pnpm run build` — runs `typecheck` first, then recursively runs `build` in all packages that define it
- `pnpm run typecheck` — runs `tsc --build --emitDeclarationOnly` using project references

## Packages

### `artifacts/api-server` (`@workspace/api-server`)

Express 5 API server. Routes live in `src/routes/` and use `@workspace/api-zod` for request and response validation and `@workspace/db` for persistence.

- Entry: `src/index.ts` — reads `PORT`, starts Express
- App setup: `src/app.ts` — mounts CORS, JSON/urlencoded parsing, routes at `/api`
- Routes: `src/routes/index.ts` mounts sub-routers
  - `health.ts` — GET /api/healthz
  - `user.ts` — GET/POST /api/user/profile
  - `simulation.ts` — POST /api/simulation/* and GET /api/simulation/scores
  - `missions.ts` — GET/POST /api/missions/*
  - `habits.ts` — GET/POST /api/habits
- Depends on: `@workspace/db`, `@workspace/api-zod`, `openai`

### `lib/db` (`@workspace/db`)

Database layer using Drizzle ORM with PostgreSQL.

- `src/schema/userProfile.ts` — user_profile table
- `src/schema/habits.ts` — habits table
- `src/schema/streaks.ts` — streak and check_in_log tables
- `drizzle.config.ts` — Drizzle Kit config (requires `DATABASE_URL`)

### `lib/api-spec` (`@workspace/api-spec`)

OpenAPI 3.1 spec and Orval config. Run codegen: `pnpm --filter @workspace/api-spec run codegen`

### `lib/api-zod` (`@workspace/api-zod`)

Generated Zod schemas from the OpenAPI spec.

### `lib/api-client-react` (`@workspace/api-client-react`)

Generated React Query hooks and fetch client from the OpenAPI spec.
