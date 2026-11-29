# Project map — Poetic Fiddle (review 2026-11-29)

## What it is

A Next.js 16 (App Router) + TypeScript web app: a `.poem` editor (CodeMirror 6)
with a live in-browser preview, Supabase-backed auth/save/share, and a
public SSR share/remix surface. Deployed to Vercel at
`https://www.poeticfiddle.com/`. Single maintainer (`@warwickallen`/
`@Warwick-Allen`), worked by a multi-agent autonomous pipeline per
`AGENTS.md`. Revision reviewed: `fb9d6e0` (tip of `main` at clone time).

Consumes the `poetic` framework's browser-safe renderer as a tag-pinned
release-tarball dependency (`poetic@6.5.0`) — never forks/reimplements the
`.poem` parser/renderer (confirmed in `package.json`).

## Size and shape

- `src/`: 117 TS/TSX files, ~14,400 lines (app + lib + components).
- Heavy co-located test suite: nearly every `src/lib/*.ts` and
  `src/components/*.tsx` has a matching `*.test.ts(x)`, several components
  also have `*.a11y.test.tsx`.
- `scripts/`: 20 Node scripts (CI/tooling helpers: changelog assembly,
  dependency-audit gate, Supabase-auth-drift check, workflow-wiring check,
  favicon generation, data export, e2e seeding), most with their own
  `*.test.mjs`.
- `supabase/`: 3 migrations, pgTAP tests (`rls_test.sql`, `heartbeat_test.sql`).
- `e2e/`: 2 Playwright specs (`a11y.spec.ts`, `poem-link-gestures.spec.ts`).
- `docs/`: REQUIREMENTS.md, IMPLEMENTATION-PLAN.md, OBSERVABILITY-PLAN.md,
  TRIAGE.md, RELEASE-RUNBOOK.md, PRIVACY-EXPORT-DELETE-RUNBOOK.md,
  CSP-REVIEW-CHECKLIST.md.
- `tech-debt/`: 93 frozen archive files (`TD-PPpfid-*.md`), per
  `TECH-DEBT.md` policy — superseded by GitHub-issue tracking; never add to
  this directory.
- `.github/workflows/`: 9 workflows (`ci.yml`, `codeql.yml`,
  `commit-format.yml`, `dependency-audit.yml`, `release.yml`,
  `changelog-section.yml`, `check-poetic-release.yml`,
  `required-checks-drift.yml`, `supabase-auth-drift.yml`).

## Stack

- Next.js 16 (App Router), React 19.3.1, TypeScript, Tailwind v4.
- CodeMirror 6 (`@uiw/react-codemirror`) with a custom `.poem` StreamLanguage
  mode (`src/lib/poem-syntax.ts`).
- Supabase (`@supabase/supabase-js`): Postgres, Auth, RLS.
- `poetic` (browser-safe renderer, tag-pinned tarball dependency), DOMPurify
  (server: over `jsdom`; client: native DOM) for sanitisation, strict CSP
  (`src/lib/csp.ts`) + sandboxed `srcDoc` iframes for preview/share isolation.
- `@sentry/nextjs` for server-side error/log capture (no client-side
  collection).
- Vitest + React Testing Library (unit/component), Playwright + axe-core
  (a11y/e2e), pgTAP via Supabase CLI (`supabase test db`) for RLS.

## Status (per docs/IMPLEMENTATION-PLAN.md and recent history)

- M0–M9 are all marked delivered; all W5–W16 items are marked done.
- **No live Supabase project currently backs production** (issue #418/#422,
  disclosed and deliberate — a cost decision, not an incident): the app
  degrades gracefully — editor/preview/local drafts work; sign-in, save,
  share show an "unavailable right now" state. This is long-standing,
  carried since the last review and the one before it.
- `main`'s CI is currently green (checked via `gh run list --branch main`:
  dependency-audit, required-checks-drift, check-poetic-release all
  `success`; one unrelated Dependabot-updates run shows `failure` on an
  npm/yarn group, not part of the required `CI` check).
- 15 commits landed since the 2026-10-27 review, mostly dependency bumps,
  plus: a bounded `listPoems` query fix (#562), a dependency-audit gate fix
  giving it a `main` baseline (#565), an e2e seeding addition covering
  signed-in a11y and `/share/<id>` (#573), and doc fixes to
  IMPLEMENTATION-PLAN.md (#569, #572) and a "no-backend" callout (#568).
- Open issues from the 2026-10-27 review still outstanding: #552 (Privacy
  Policy says cookie-based session, code uses localStorage), #553
  (duplicated env-var validation / hook return-type shape), #554 (README
  gives no EBADENGINE/Docker fix, one unsuppressed lint warning), #555
  (`scripts/export-poet-data.mjs` under-covered). New issues since: #566
  (baselined audit can't see a dep moving dev→prod), #570 (cut v1.0.0 —
  owner decision), #571 (IMPLEMENTATION-PLAN §7 still reads as if W1–W16
  are pending, though all are marked done above it).
- Reproduced locally: `npm ci` fails outright with `EBADENGINE` under Node
  v26 (this environment's Node) against the `engines.node: "22.x"` /
  `engine-strict=true` pin — the exact gap issue #554 already names. Not a
  new finding; corroborates #554 rather than re-filing it.

## Sampling strategy for this review

Given ~14.4k lines of application TypeScript plus a comparable amount of
tooling/test code, and a strong existing baseline (four prior reviews, all
headline risks from the most recent already resolved or already tracked):
read exhaustively in security-, auth-, and data-boundary-sensitive modules
(`src/lib/poems-store.ts`, `render-share.ts`, `sanitize-poem.ts`, `csp.ts`,
`supabase-server.ts`, `account.ts`, the `/api/account/*` routes, the
Supabase migrations and RLS policies, `embed-hosts.ts`); sample the rest
(components, remaining `src/lib` helpers, scripts) for consistency,
duplication, and drift against what the docs claim; corroborate with the
project's own tooling (lint/typecheck/test/build/audit) rather than
re-deriving judgements the last four reviews already made, focusing new
reading on what has changed since 2026-10-27 and on dimensions (UX,
OPS, GOV) less exhaustively covered by the dependency- and security-heavy
recent history.
