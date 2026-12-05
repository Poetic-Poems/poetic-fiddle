# Summary

## What this project is

Poetic Fiddle is a web-app editor for the `.poem` authoring format: a CodeMirror-based editor with a real-time, in-browser HTML preview, Supabase-backed accounts, and database-backed save/share (permalinks), aimed at non-technical poets. It is built on Next.js (App Router) and React 19 in TypeScript, and consumes a separate "poetic" npm package — distributed as a tag-pinned, integrity-hashed release tarball — for the actual `.poem` parsing and rendering, so that logic is never duplicated here.

It is a single-maintainer MVP: `docs/IMPLEMENTATION-PLAN.md` records milestones M0 through M9 as fully delivered, and the project is maintained with heavy AI-agent involvement under a strict convention (every change via a squash-merged, CI-gated pull request). It has been reviewed five times before this pass (2026-07-23 through 2026-10-27), each time maturing further; 326 tracked files, ~14,400 lines of TypeScript/TSX under `src/`, 644 automated tests.

## Overall assessment

Poetic Fiddle remains a well-engineered project for its size, and this pass finds **no Critical or High-severity issues** — a first for this review series, which has previously had to lead with a live secrets-adjacent gridlock or an unaddressed production outage. Architecture, code quality, security fundamentals, and observability are all still unusually disciplined for a single-maintainer MVP: a consistent hook-composition pattern with zero circular dependencies, zero `any`-escapes or suppressed lint/type errors, a well-designed untrusted-content boundary (shared sanitiser config, sandboxed `srcDoc` iframes, nonce-based CSP, bearer-token auth with no ambient cookies), and Sentry scrubbing disciplined enough to be enforced by the type system rather than just policy.

The headline risk this pass is process, not code: an earlier review run (`review/2026-11-29`) was interrupted after filing six tech-debt issues but before ever opening its pull request, and sat as an orphan branch, unflagged, for four days — alongside it, one genuine finding (misleading "Try again" messaging on the now-months-old no-backend state) never made it into the tracker at all until this review recovered it. The single most important thing to act on is closing that loop (R-02), both because it's a live gap right now and because it's the fourth or fifth instance of this repository's pipeline leaving dangling branches that only a human can retire. Otherwise, the two findings worth prioritising in code are a live but currently-contained `cross-spawn`/`ws` dependency advisory pair (R-01, a one-command fix) and a usability regression where the live preview silently resets scroll position and expanded sections on every edit (R-05).

## Headline strengths

- Zero circular dependencies, zero lint errors beyond one deliberate pre-existing warning, zero `any`-escapes/suppressed type errors, and zero TODO/FIXME/HACK markers anywhere in `src`, `scripts`, or `supabase`.
- A genuinely layered untrusted-content security boundary: one shared sanitiser config used at both the client-preview and SSR-share call sites, sandboxed nonce-gated iframes, and bearer-token (never cookie) auth on every state-changing API route [F-SEC-01, F-SEC-02].
- CI is unusually mature for the project's size: a single required check aggregates all conditional jobs, a dedicated workflow-wiring check guards against silent required-check gaps, and branch-protection drift is checked weekly against GitHub's own API [F-CI-01].
- Documentation is kept honest rather than aspirational — the no-backend production state, the self-review governance model, and CSP rationale are all disclosed candidly rather than glossed over [F-GOV-01, F-GOV-02].
- Test coverage of the riskiest paths (RLS, account deletion/export, auth) is the best-covered code in the repository, not an afterthought, and the suite is green (644/644) with no flaky patterns found [F-TEST-01].

## Headline risks

- An interrupted review run left an orphan branch with tech debt already filed in the tracker but no pull request ever opened, unnoticed for four days, and silently dropped one genuine finding in the process [F-GOV-02].
- A months-old, deliberately indefinite "no production backend" state is still described to visitors with language ("right now", "Try again") that implies it is transient and retriable, when it is neither [F-UX-03].
- A live critical-severity dependency advisory (`cross-spawn`) and a high one (`ws`) are on `main` right now, contained to dev-only tooling but not yet caught by the weekly audit schedule [F-SEC-02, F-DEPS-01].
- The live poem preview fully reloads its sandboxed iframe on every debounced edit, silently discarding scroll position and any expanded preview section [F-UX-01].
- The highest-complexity function in the codebase (`handlePreviewClick`, ~170 lines, 25 branches) has no natural next place to grow into [F-CODE-01].

## Scope and method

Examined exhaustively: all of `src/lib` and `src/components`, every API route, every SQL migration and pgTAP test file, and every document under `docs/`. Sampled representatively: `scripts/` (each has a colocated test; a sample was read rather than every line of every script) and the broader test suite (structure and patterns checked across all 61 files; full content read for a sample). Governance and process evidence — open issues, pull requests, workflow run history — was gathered live against the repository via `gh`, not inferred from the checked-out tree alone.

Automated checks actually run this pass, against the exact revision reviewed (`fb9d6e0782ebe8bc877cf5a659784f042950aad4`): `npm ci` (had to be run with `--engine-strict=false`; see F-TOOL-01), `npm run lint`, `npm run typecheck`, `npm run format:check`, `npm test` (644/644 passing), and `npm audit`/`npm run audit` (the project's own baseline-aware gate, which surfaced F-SEC-02/F-DEPS-01 directly). Three dimension reviews (ARCH+CODE, SEC+DATA, PERF+UX+OPS) were parallelised across subagents and their findings verified and written up by the lead reviewer; TEST, DEPS, TOOL, CI, DOC, and GOV were reviewed directly, substantially corroborated against — and in several cases directly reused from, after independent re-verification on the identical revision — the dimension work already completed (but never published) by the interrupted 2026-11-29 review run.

Not run locally, as disproportionate to this review's scope: `npm run test:a11y` (needs a Chromium install and a local Supabase/Postgres stack) and `npm run test:db` (needs a local Supabase instance). Both are corroborated instead by reading the relevant specs/migrations directly and by this repository's own green CI runs of those jobs. Internationalisation (part of UX) is judged inapplicable — English-only is a documented, deliberate MVP scope boundary, not a gap.
