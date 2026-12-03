# Recommendations

Ordered by severity first, then by effort (quick wins before long campaigns at equal severity). There are no Critical or High findings this pass, so this list opens with Medium-severity items. Eight Low-severity findings already have an open, correctly-scoped GitHub issue tracking them and are cited in `02-findings.md` rather than repeated here as a new recommendation (F-ARCH-03→#582, F-CODE-02→#553, F-TEST-01→#581, F-DEPS-02→#583, F-TOOL-01→#554/#584, F-CI-01→#570, F-DOC-01→#571, F-GOV-01→#583), and F-ARCH-02 is advisory only (no present compromise, so not filed as debt).

| ID | Recommendation | Severity | Effort | Addresses |
|---|---|---|---|---|
| R-01 | Clear the live cross-spawn/ws advisories now | Medium | Small | F-SEC-02, F-DEPS-01 |
| R-02 | Close out the orphaned 2026-11-29 review branch | Medium | Small | F-GOV-02 |
| R-03 | Fix the indefinite-outage retry messaging | Medium | Small | F-UX-03 |
| R-04 | Extract handlePreviewClick's branches into named helpers | Medium | Medium | F-CODE-01 |
| R-05 | Preserve preview-iframe interaction state across srcDoc swaps | Medium | Medium | F-UX-01 |
| R-06 | Narrow or document the heartbeat RPC's anon grant | Low | Small | F-SEC-01 |
| R-07 | Add a render-seam test across the preview/SSR paths | Low | Small | F-ARCH-01 |
| R-08 | Make the "link copied" status announcement unambiguous | Low | Small | F-UX-02 |

## R-01 — Clear the live cross-spawn/ws advisories now

**Severity:** Medium · **Effort:** Small · **Addresses:** F-SEC-02, F-DEPS-01

**Current state:** `npm audit` reports a critical advisory in `cross-spawn` (GHSA-ghv9-86vm-4v8m, published 2026-12-01) and a high advisory in `ws` (GHSA-37g9-w4hg-h9qr), both reachable only through devDependency tooling chains (eslint, Playwright). Both are fixable via `npm audit fix`. The weekly `dependency-audit.yml` schedule last ran clean on 2026-11-30, before the cross-spawn advisory existed, so it won't be caught until its next run; no open PR is blocked, because the PR-mode gate only fails on advisories new relative to `main`.

**Intended end state:** `npm audit` on `main` reports zero high/critical advisories (or, if a direct fix isn't available for one of them without a breaking bump, the `check-dependency-audit.mjs` suppression mechanism is used deliberately and visibly, the same way the existing `braces`/GHSA-vfj7-8cjw-p6xm exception already is — not left to lapse silently until the next scheduled run surfaces it).

**Approach:** Run `npm audit fix` on a branch, verify `package-lock.json`'s changes are dev-dependency-only bumps with no breaking semver jump, run the full `build` job locally (lint/typecheck/format/test/build) to confirm nothing in the toolchain regresses, and merge. No dependency on any other recommendation here.

## R-02 — Close out the orphaned 2026-11-29 review branch

**Severity:** Medium · **Effort:** Small · **Addresses:** F-GOV-02

**Current state:** `origin/review/2026-11-29` carries a complete-but-unconsolidated dimension review (all 13 `worknotes/findings-*.md` written, `review-state.json` still `in-progress`) with no pull request ever opened from it. Its tech-debt-filing step already ran — issues #579–#584 are open and correctly cross-reference it — but the review itself was never delivered, and nothing noticed for four days.

**Intended end state:** The orphan branch is deleted (its durable record is the six already-filed issues, plus this review's F-UX-03 recovering the one item that run never got to file), and — separately, since this recommendation is scoped to the one incident, not the general tooling gap — issue #485 (`close-void-github-items.sh` silently drops candidates) remains the pointer for whoever eventually fixes the general pattern of reviews/PRs not reliably reaching a terminal state.

**Approach:** This is an **owner decision** (branch deletion is one of the mechanical acts this repository's conventions reserve for a human or a higher-privileged pipeline stage, per the established pattern in closed issues #234/#241/#263/#369/#375/#413/#431-#432 — no pipeline stage here deletes branches itself). File as tech debt with the suggested remedy stated plainly; do not attempt the deletion from this review.

### Default: delete `review/2026-11-29` once this review (2026-12-03) has landed, since its findings are now either filed (#579–#584) or recovered (F-UX-03 → the issue R-03 files).
Owner decision: yes

## R-03 — Fix the indefinite-outage retry messaging

**Severity:** Medium · **Effort:** Small · **Addresses:** F-UX-03

**Current state:** `BACKEND_UNAVAILABLE_MESSAGE` ("Sign-in and saving aren't available right now...") is shown with a "Try again" button in `Editor.tsx`, `PoemsDashboard.tsx`, and `error.tsx`, for a backend outage that is disclosed internally as deliberate and indefinite, not transient — and has now held for several months.

**Intended end state:** The copy shown to a poet on this specific path no longer implies the outage is imminently resolvable or that retrying can succeed; "Try again" is either removed from this path or relabelled, while remaining in place on `error.tsx`'s genuine transient-error branch where it is legitimately useful.

**Approach:** Edit the shared `BACKEND_UNAVAILABLE_MESSAGE` string in `src/lib/backend-health.ts` and audit each of its three call sites individually, since `error.tsx` conflates this message with a different, genuinely transient error case that should keep its own retry affordance. Small, self-contained copy change; no dependency on other recommendations.

## R-04 — Extract handlePreviewClick's branches into named helpers

**Severity:** Medium · **Effort:** Medium · **Addresses:** F-CODE-01

**Current state:** `src/lib/poem-toggles.ts`'s `handlePreviewClick` (lines 39-209) is a single ~170-line closure with 25 `if` statements covering eight distinct concerns (postscript toggle, analysis show/hide/selector, song-embed, in-page anchor, protocol gate, modified-click fallthrough).

**Intended end state:** Each branch is its own named helper function that `handlePreviewClick` dispatches to by event-target inspection, with identical runtime behaviour — `poem-toggles.test.ts`'s existing 1128 lines of tests pass unchanged (asserting behaviour, not internal structure).

**Approach:** Extract one helper per concern, keeping the existing early-return/dispatch order intact to avoid behavioural drift; run the full `poem-toggles.test.ts` suite after each extraction rather than in one large refactor.

## R-05 — Preserve preview-iframe interaction state across srcDoc swaps

**Severity:** Medium · **Effort:** Medium · **Addresses:** F-UX-01

**Current state:** `PoemPreview.tsx` rebuilds the iframe's `srcDoc` wholesale on every debounced edit (200ms), which is a full nested-browsing-context navigation. Scroll position and any `aria-expanded`/`postscript-expanded`/`data-selected` state set by `poem-toggles.ts`'s click handlers are lost on every such swap.

**Intended end state:** A poet who has scrolled or expanded a section in the live preview, then continues editing elsewhere in the source, does not see the preview jump back to the top or collapse that section on the next debounced re-render.

**Approach:** Either (a) snapshot the iframe's scroll position and the relevant toggle attributes before replacing `srcDoc`, and reapply them in the new document's `onLoad`, or (b) move toward patching the existing iframe document's content in place for same-shape updates, reserving a full `srcDoc` replacement for structural changes. (a) is the smaller change and the more obviously safe one to attempt first. Scope as its own PR, separate from any other preview-related work, since it touches both `PoemPreview.tsx` and `poem-toggles.ts`.

## R-06 — Narrow or document the heartbeat RPC's anon grant

**Severity:** Low · **Effort:** Small · **Addresses:** F-SEC-01

**Current state:** `bump_heartbeat()` is granted to `anon` in `supabase/migrations/20260926225141_heartbeat.sql:46`, so the route's `CRON_SECRET` check at `src/app/api/heartbeat/route.ts` is bypassable by anyone with the public anon key calling the RPC directly.

**Intended end state:** Either the grant is narrowed to the role the route itself authenticates as (so the RPC enforces the same boundary the route does), or a migration comment explicitly documents that the `anon` grant is deliberate and that `CRON_SECRET` only gates noisy HTTP traffic, not the RPC itself — so the next person adding a similarly-shaped RPC doesn't copy the pattern assuming it's safe by default.

**Approach:** Given the function's current blast radius is nil, documenting the deliberate choice is the lower-risk option; narrowing the grant is the more defensive one and should be preferred if there's no reason `anon` needs direct RPC access (check whether anything other than the route itself currently calls it that way).

## R-07 — Add a render-seam test across the preview/SSR paths

**Severity:** Low · **Effort:** Small · **Addresses:** F-ARCH-01

**Current state:** `try-render-poem.ts` (browser preview) and `render-share.ts` (SSR share page) both call `poetic/browser`'s `renderPoem()` the same way today, but no test asserts they stay in agreement — each side is only tested against its own fixtures.

**Intended end state:** One test runs the same `.poem` fixture through both `tryRenderPoem` and `renderSharedPoemHtml` and asserts the underlying rendered markup matches, modulo the deliberate embed-activation difference between the two contexts.

**Approach:** Extend `render-share.test.ts` (or add a new seam-test file) rather than modifying either production call site; this is a test-only addition.

## R-08 — Make the "link copied" status announcement unambiguous

**Severity:** Low · **Effort:** Small · **Addresses:** F-UX-02

**Current state:** `Editor.tsx:315-321` conditionally mounts a new `role="status"` element on copy rather than mutating an already-present live region's text, which is the less consistently-supported announcement pattern across screen readers.

**Intended end state:** The "link copied" confirmation uses a permanently-rendered status node whose text content is set and cleared, removing the reliance on insertion-announcement behaviour.

**Approach:** Render the `role="status"` span unconditionally and toggle its text content (and an auto-clear timeout) instead of conditionally mounting/unmounting it; update `Editor.share.test.tsx`'s assertions to match the new always-present node.
