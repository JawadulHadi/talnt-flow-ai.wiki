# Architecture

A developer's map of the codebase. The full design, with data-flow and agent-loop diagrams, is in [docs/ARCHITECTURE.md](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/docs/ARCHITECTURE.md). Coding rules are in [AGENTS.md](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/JawadulHadi/talnt-flow-ai/blob/main/CONTRIBUTING.md).

## Stack

TanStack Start (React 19, SSR) · TanStack Router (file routes) · zustand · Tailwind CSS v4 · Anthropic SDK · Vite + Nitro on Vercel

## Key files

| File | Responsibility |
| --- | --- |
| `src/stores/ats-store.ts` | All ATS state and actions, persistence, and the `migrateAtsState` migration |
| `src/lib/ats/storage-service.ts` | Persistence adapter. Swap it to move from `localStorage` to a backend. |
| `src/lib/ats/analytics.ts` | KPIs, funnel, velocity, source ROI, diversity |
| `src/lib/ats/scoring.ts` | Deterministic STAR score and verdict |
| `src/lib/ats/agent.ts` | Agent snapshot, tool executors, proposal validation, local rules (runs on client and server) |
| `src/lib/ats/agent.server.ts` | Claude tool-use loop and scorecard summary (server only) |
| `src/lib/ats/agent.functions.ts` | Server functions the browser calls |
| `src/lib/ats/ai-service.ts` | Client entry point: tries Claude, falls back to the local engines |
| `src/routes/*.tsx` | One file per page |

## Principles

1. **One source of truth.** Every change goes through a store action, so analytics always agree with the pipeline.
2. **Migrations, not new keys.** Persisted shape changes bump the store `version`. Renaming the storage key would wipe users' data.
3. **AI is optional.** Every AI feature has a deterministic local fallback.
4. **The agent proposes, people decide.** The agent gets read-only tools over a minimised snapshot.
5. **Theme tokens only.** Components use semantic colour tokens, so all four themes stay readable.

## Tests

`npm test` runs the unit tests in `src/lib/ats/ats.test.ts`. They cover scoring, analytics, store actions (including duplicates, rejection and unique IDs), the persistence migration, and the agent (validation, data minimisation, local fallback).
