# Ember

Ember is an open-source platform to **create, operate, and evolve personal agents**. This file holds
the invariants and the operational rules for any agent, human or AI, working in this repository.

## What Ember is

A hosted **Forge** turns a user's problem (or a file they already use) into a live agent in its own
workspace that keeps personalizing itself. One loop, over any domain: **create → operate → evolve**.
Full picture: [`docs/architecture.md`](docs/architecture.md).

## Architecture invariants

- **Five layers** — surface · control · substrate · runtime · record.
- **One recursive primitive** — the forge, operator, and evolver are configs of a single agent
  shape (`instructions · tools/ · skills/ · channels · gate · schemas`). Agent behavior is
  versioned *data*, not code. Tuning an agent is a diff, not a rewrite.
- **Own the mind, rent the body** — own the definition substrate, the tool-pack, the
  memory/evolution model, the surface, and the absorption engine. Rent the runtime (agent loop +
  sandbox + inference) behind the `ExecutionHost` seam. Never adopt a runtime's proprietary
  primitives as product layers.
- **Own the record** — the per-user workspace-as-data lives in our own portable, S3-compatible
  store, never a vendor-locked primitive. The runtime FUSE-mounts it for reads; write-back (gated
  diffs) commits through our own git/DB path.
- **Gated evolution** — no agent free-form self-modifies live. Propose a diff → test against frozen
  fixtures → surface at the gate → user approves → versioned, revertable commit.
- **The gate is the user's** — no loop auto-completes; "needs you" is a gate, not a failure.

## Architecture guardrails

- Don't adopt a runtime's proprietary primitives (memory/eval/consolidation/credentials) as
  product layers — keep them in our own store behind the `ExecutionHost` seam. **Own the mind,
  rent the body.**
- The per-user record lives in our own portable store. Never make it depend on a single vendor's
  durable primitive.
- No agent path may free-form self-modify a live workspace — evolution is always propose → test →
  approve → versioned diff.

## Conventions

- **Package manager:** bun (never npm/yarn).
- **Linter:** Biome (never ESLint/Prettier).
- **Auth:** Better Auth (never NextAuth).
- **Deploy:** Vercel. **Runtime:** eve.
- **Web:** TypeScript / Next.js (installable PWA). **Design:** the Broomva Design System —
  cool-blue, calm, glass-earned; plain voice, sentence case.

The app scaffold (Next.js/bun/Biome/Better Auth) lands under `app/` (or `apps/web/`) as it's built.

## Development principles

Four disciplines, each backed by a concrete behavior (not a slogan):

| Principle | The concrete behavior |
|---|---|
| **Think before coding** | Enumerate the dependency chain — upstream (what this depends on) + downstream (what depends on it), with file paths — before a substantive change. |
| **Simplicity first** | No code nobody asked for. The simplest thing that works well. |
| **Surgical changes** | Diffs touch only what they must. |
| **Goal-driven** | Validate by *interacting* (run it, see it), not by reasoning. Reasoning isn't validation. |

## Setup

This repo is governed by [bstack](https://github.com/broomva/bstack), the Broomva Stack agent harness.

```bash
npx skills add broomva/bstack   # install the harness (governance, hooks, primitives)
bun install                     # dependencies
```

## The work loop

1. **Snapshot before acting** — `git status`, branch, open PRs, CI state. Plans built on stale
   state fail silently.
2. **Ticket** — every significant unit of work is tracked. No significant work without one.
3. **Branch → PR → CI → merge** — never commit straight to `main`; never merge with failing checks.
4. **Dependency-chain reasoning** — before a substantive change, write the upstream + downstream
   file/function list in the PR body.
5. **Validate by interacting** — run the change (build, dev server, the affected flow) and capture
   evidence before claiming it works.
6. **Clean tree discipline** — a clean `git status` is the only reliable reset point; start each
   new unit of work from one.

## Gates (see `.control/policy.yaml`)

- **G1 — No secrets** committed. Use `.env` (gitignored); never paste keys into code or chat.
- **G2 — No destructive ops** (force-push to `main`, history rewrite, bulk delete) without explicit
  confirmation.
- **G3 — No merge on red** — CI must be green.
- **G4 — Governance present** — `CLAUDE.md`, `AGENTS.md`, `.control/policy.yaml` must exist.

## Verification

Run `bun run build`, lint, and tests before opening a PR. Never merge with failing checks.
