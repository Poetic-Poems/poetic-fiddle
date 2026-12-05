# Findings

This review covers all 13 dimensions of the project-review checklist. No dimension was judged inapplicable outright, though internationalisation (part of UX) and some of PERF's load/scale concerns are noted as not meaningfully applicable to a low-traffic, English-only poetry editor. See `01-summary.md` for scope and method.

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 0 |
| Medium | 5 |
| Low | 12 |

## Architecture and design (ARCH)

**Strengths:** The hook-composition seam is deliberate and consistently followed: `Editor.tsx` is presentation-only and delegates every state transition to `usePoemPersistence` → `usePoemCrud`/`useSignInMigration`, and a circular-dependency check over `src` (121 files) finds zero cycles. Config/secrets handling is unusually mature for a single-maintainer MVP: `.env.example` documents a `NEXT_PUBLIC_*` sensitivity tier, every Supabase client is built lazily so a missing env var fails at first use rather than at `next build` time, and the app degrades gracefully (via `useBackendHealth`) now that the production Supabase project has actually been deleted for cost reasons — `docs/IMPLEMENTATION-PLAN.md` §6.3 documents that real-world state accurately. `docs/REQUIREMENTS.md` already specs Phase 2 publishing in detail with none of that code built yet — proportionate, non-speculative design.

### F-ARCH-01 — No seam test pins the editor-preview and SSR-share renderer paths together · **Low**

**Evidence:** `src/lib/try-render-poem.ts:1-16` (browser preview path) and `src/lib/render-share.ts:106-119` (SSR share path) both call `renderPoem()` from `poetic/browser` with no options object; each side's test file exercises the real, pinned `poetic` package against only its own fixtures. No test file imports both, so nothing asserts the same `.poem` source renders identically through both paths.

**Impact:** The two call sites already agree on contract today (identical call shape, shared `POEM_SANITIZE_CONFIG` and `EMBED_ALLOWED_HOSTS`), so this is a latent gap rather than a live bug: a future edit that touches one call site but not the other, or a `poetic` bump that changes `renderPoem`'s output in a way only one side's fixtures exercise, would surface to users before any test caught it.

**Direction:** Addressed by R-07.

### F-ARCH-02 — use-poem-crud.ts is an eight-responsibility orchestration hook · **Low**

**Evidence:** `src/lib/use-poem-crud.ts` (390 lines) owns draft state + debounced render, anonymous-remix-seed persistence, open/load, save, share/unshare, per-poem remix override, sign-in-prompt gating, and link-copy UX — 14 local state variables in one hook.

**Impact:** Not a problem today — each concern is cleanly separated in the returned object shape and individually tested — but it's the shape a God Hook takes as it grows: the next cross-cutting capability has only one place to land.

**Direction:** No action needed now; if a future change touches more than one of these concerns at once, split save/share/remix into sibling hooks the way `useSignInMigration` was already split out. Not filed as tech debt — advisory only, no present compromise.

### F-ARCH-03 — poem-toggles.ts reimplements poetic.js's DOM contract with no compiler-enforced seam · **Low**

**Evidence:** `src/lib/poem-toggles.ts` lines 38-221 hand-reimplement `poetic.js`'s postscript-toggle/analysis/song-embed click delegation against class names and attributes owned by the upstream `poetic` repo; `poetic.d.ts`'s ambient shim covers only `renderPoem`/`parseAndAugment`/`renderPoemPage`, not this DOM contract.

**Impact:** A `poetic` version bump that renames a relevant class/attribute fails silently at the type level; only `poem-toggles.test.ts`'s real-render tests would catch it.

**Direction:** Already filed and refined as issue #582 — cited, not re-filed.

**Parked issue #457 check:** `PoemsDashboard.tsx:19-21`'s comment pointing at the parked orchestration-extraction trigger was checked against `git log` for that file — the comment's own commit is the most recent one touching the file, so no material change has occurred since it was written, and it is correctly not re-flagged.

## Code quality and maintainability (CODE)

**Strengths:** `npm run lint` and `tsc --noEmit` are genuinely clean (one deliberate, comment-explained lint warning aside, already tracked). A repo-wide grep for `any`-casts, `@ts-ignore`/`@ts-expect-error`, and risky non-null assertions in `src` returns zero hits, as does a grep for `TODO|FIXME|HACK`. `poems-store.ts`'s CRUD functions follow one disciplined, repeated shape with a `@throws` doc comment on every exported function.

### F-CODE-01 — handlePreviewClick is the codebase's highest-complexity single function · **Medium**

**Evidence:** `src/lib/poem-toggles.ts`'s `handlePreviewClick` closure (lines 39-209, ~170 lines inside a 266-line file) contains 25 `if` statements and roughly a dozen distinct early-return branches: postscript-toggle, analysis-show, analysis-hide, analysis-selector, song-embed, in-page anchor, protocol-gate, and modified-click-fallthrough, each with its own nested try/catch.

**Impact:** The densest branching logic in the codebase. Heavily commented and covered by the suite's largest test file (`poem-toggles.test.ts`, 1128 lines), but a future addition to this click-delegation surface has nowhere to go but into this one function.

**Direction:** Addressed by R-04.

### F-CODE-02 — Env-var validation and a hook return-type shape are each duplicated · **Low**

**Evidence:** `src/lib/supabase-server.ts`'s `getSupabaseServer`, `getSupabaseAdmin`, and `getSupabaseForToken` each hand-roll their own env-var check. `src/lib/use-poem-crud.ts`'s `UsePoemCrudResult` and `src/lib/use-poem-persistence.ts`'s `UsePoemPersistenceResult` independently restate ~35 lines of near-identical nested type shape.

**Impact:** Verified by direct inspection to match exactly; low risk today but the textbook shape of copy-pasted logic/types that diverges further with each edit touching only one copy.

**Direction:** Already filed and refined as issue #553 — cited, not re-filed.

## Security (SEC)

**Strengths:** The untrusted-content boundary is genuinely well-designed: a single shared `POEM_SANITIZE_CONFIG` (`src/lib/sanitize-poem.ts`) is applied at both call sites (client-side DOMPurify, jsdom-hosted DOMPurify for SSR), and rendered poem HTML never reaches the top-level document — it's always confined to a sandboxed, nonce-gated `srcDoc` iframe. The site CSP uses a real per-request nonce, not `unsafe-inline`; the embed host allow-list is a genuine single source of truth shared by the sanitiser and two separate CSPs; RLS policies are default-deny and scoped `to authenticated`; both security-definer functions set `search_path = ''`; and state-changing API routes authenticate via a verified bearer token, never an ambient cookie — which structurally rules out CSRF against them. No `dangerouslySetInnerHTML`, `eval`, or home-rolled crypto anywhere in `src/`. No live secrets found in `.env.example`, `.mcp.json`, or `supabase/config.toml`.

### F-SEC-01 — `bump_heartbeat()` RPC is grantable directly to `anon`, bypassing the route's `CRON_SECRET` check · **Low**

**Evidence:** `src/app/api/heartbeat/route.ts` gates the write behind a `timingSafeEqual` check of `CRON_SECRET`, but `supabase/migrations/20260926225141_heartbeat.sql:46` does `grant execute on function public.bump_heartbeat() to anon;`. `anon` is reachable by anyone holding the public anon key. Anyone can call `supabase.rpc('bump_heartbeat')` directly, fully bypassing the route's own auth check.

**Impact:** Decorative HTTP-layer check; today's blast radius is nil (the function only advances one timestamp row), but the pattern — a route enforcing an auth check the underlying RPC doesn't itself enforce — stops being safe the day a similarly-shaped RPC is added for something less inert.

**Direction:** Addressed by R-06.

### F-SEC-02 — `cross-spawn` critical / `ws` high advisories on `main`, not yet caught by the weekly audit · **Medium** (dev-only; would rank Critical/High if production-reachable)

**Evidence:** `npm audit` on the current tree shows `cross-spawn 7.0.0-7.0.6` critical (GHSA-ghv9-86vm-4v8m, command injection on Windows when spawning batch files, published 2026-12-01) and `ws 8.0.0-8.22.2` high (GHSA-37g9-w4hg-h9qr, memory-exhaustion DoS), both fixable via `npm audit fix`. Both are devDependencies reached only via eslint/playwright tooling chains — not present in `dependencies` or the deployed bundle. The weekly `dependency-audit.yml` cron last ran clean on 2026-11-30, *before* the cross-spawn advisory was published, so it hasn't been caught yet; it doesn't block any open PR because the PR-mode gate only fails on advisories new relative to `main`, and this is already on `main`.

**Impact:** Applying the "weighing a dangerous defect" rule: the advisory itself is Critical-severity, but containment is currently real — not reachable from the running app or any untrusted input path, only from local/CI tooling invocations. That containment is a property of today's dependency graph, not an enforced boundary, so Medium rather than discounted entirely.

**Direction:** Addressed by R-01. (Also recorded as F-DEPS-01 below — one finding, two dimensions.)

## Testing and quality assurance (TEST)

**Strengths:** A healthy, well-proportioned mix: 53 Vitest unit/component test files, 3 jest-axe a11y smoke tests, 2 real-browser Playwright specs, and 2 pgTAP files (`rls_test.sql` carries a 34-assertion plan covering RLS positive/negative paths, share-id minting, `allow_remix` resolution, the share payload's no-user-graph-leak property, and cascading account deletion). Both account-delete and account-export API routes have direct, well-targeted route-level tests. A grep for `setTimeout`/`sleep` across all test files turns up exactly one hit, a comment explaining a deliberate microtask-only drain — no real-sleep or order-dependent flake patterns found. Ran directly this pass: `npm test` → 644/644 passing across 61 files.

### F-TEST-01 — Vitest's jsdom environment re-creation dominates the test wall-clock, with a documented one-line fix unapplied · **Low**

**Evidence:** `npm test` → 644/644 passing, 203.65s wall time, with ~42% attributed to jsdom environment setup/teardown per test file. `vitest.config.ts` has no `pool`/`isolate` override, so Vitest pays this cost once per file rather than once per worker.

**Impact:** Roughly 42% of total suite time is pure environment churn — the single biggest lever on local iteration speed and CI build-job duration as the suite grows.

**Direction:** Already filed and refined as issue #581 — cited, not re-filed.

## Dependencies and supply chain (DEPS)

**Strengths:** A lean dependency surface — 13 direct runtime dependencies, 20 dev dependencies, every one traceable to a concrete need. `package-lock.json` is committed and a three-way toolchain pin (`.nvmrc`, `engines.node`, `engine-strict=true`) makes installs reproducible. Dependabot is live and actively exercised, with explicit, documented major-version holds. The `poetic` dependency's integrity is hash-pinned in `package-lock.json`, not just the URL, and a dedicated workflow watches for new upstream releases without silently auto-bumping.

### F-DEPS-01 — see F-SEC-02 above · **Medium**

Same finding, cross-referenced from the dependency-supply-chain angle. Addressed by R-01.

### F-DEPS-02 — `@sentry/nextjs` is well behind latest, with an open bump PR stale for over a month · **Low**

**Evidence:** Pinned `^11.6.0` against current registry latest well into the `11.2x` range. PR #534 opened 2026-10-18, still open, now `CONFLICTING`/`DIRTY`.

**Impact:** Sentry is the app's only error-visibility channel. A month-plus-old open bump for the observability dependency is the kind of gap that's easy to lose track of precisely because nothing user-visible depends on it.

**Direction:** Already tracked as part of issue #583 — cited, not re-filed.

## Tooling and developer experience (TOOL)

**Strengths:** `npm run build` succeeds; lint/typecheck/format:check are all clean. The npm script surface is complete with no dead scripts. `README.md`'s Development table maps 1:1 onto `package.json`. Local dev affordances are real: `supabase start` brings up a fully local Postgres+Auth stack, `scripts/seed-e2e.mjs` seeds fixtures for the a11y e2e suite, and `npm run dev` gives standard hot reload.

### F-TOOL-01 — No devcontainer, and its absence compounds the still-unfixed Node-version onboarding gap · **Low**

**Evidence:** No `.devcontainer/` exists anywhere in the repo. Independently reproduced in this review's own sandbox: Node v26 against the repo's pinned `engines.node: "22.x"` + `engine-strict=true` makes `npm ci` fail outright with `EBADENGINE`.

**Impact:** The absence of any container-based onboarding path is the one remaining manual, error-prone onboarding step — and it's the exact step this review's own sandbox hit on first contact.

**Direction:** Already filed and refined as issues #554 (text fix) and #584 (structural devcontainer fix) — cited, not re-filed.

## CI/CD and release engineering (CI)

**Strengths:** `ci.yml`'s design is genuinely sound: a single required `CI` job aggregates conditional jobs, solving GitHub's "skipped but required check never reports" problem; a dedicated workflow-wiring check guards against silent gaps in required-check coverage. `required-checks.yml` is re-verified weekly against GitHub's own API. `codeql.yml` is correctly non-blocking. `release.yml` and `docs/RELEASE-RUNBOOK.md` match step-for-step. Recent `main` CI runs are green and reasonably fast.

### F-CI-01 — The project has shipped one GitHub release in its history, now stale, and CHANGELOG.md hasn't been assembled in over two months · **Low**

**Evidence:** The only release is `v0.1.0` (2026-07-12); `package.json` is still `0.1.0`. `CHANGELOG.md`'s only heading is `## [Unreleased]` while `main` has had months of further merges and `docs/IMPLEMENTATION-PLAN.md` records M0–M9 as fully delivered.

**Impact:** Low — explicitly an owner/product decision already surfaced; production is unaffected since deployment is continuous from `main` regardless of tags.

**Direction:** Already tracked as issue #570 — cited, not re-filed; waiting on the maintainer, not on tooling.

## Performance and scalability (PERF)

**Strengths:** The live-preview path debounces at 200ms rather than re-parsing/re-rendering on every keystroke, and CodeMirror 6's incremental tokenizer means typing in a long poem doesn't re-lex the whole document. Every Supabase call is wrapped in one shared timeout helper. `listPoems` is capped and the account-export route pages its query rather than trusting an unbounded `select()`. The dashboard's reads run in parallel rather than a serial waterfall; no N+1 pattern was found anywhere in the data-access layer.

No PERF findings at Low severity or above this pass. One architectural note is recorded here but not filed standalone, since its user-visible consequence is reported as F-UX-01: `PoemPreview.tsx` recomputes the preview iframe's `srcDoc` wholesale on every debounced change, which is a full nested-browsing-context navigation rather than a DOM patch — cheap at this project's poem lengths, but the mechanism behind F-UX-01. Already-tracked issue #581 (jsdom environment re-creation) is dev-experience cost only, reported under TEST.

## Usability and accessibility (UX)

**Strengths:** Both modal dialogs use native `<dialog>` with explicit, carefully-commented focus-capture/restore logic. Every route has its own `<main>` landmark. Error/status messaging is consistently labelled (`role="alert"`/`role="status"`) across the editor, dashboard, sign-in form and account-danger-zone. Colour contrast is tested twice, deliberately: a structural jsdom test and a real-Chromium axe-core scan (because jsdom's `color-contrast` rule silently never executes), with the latter now covering signed-out, signed-in, and the public `/share/<id>` page. Internationalisation is **inapplicable**: English-only is a deliberate, documented MVP scope boundary for a poetry-authoring tool, not an oversight.

### F-UX-01 — Editing a poem silently collapses/resets anything the poet had opened or scrolled to in the live preview · **Medium**

**Evidence:** `src/components/PoemPreview.tsx:35-41` rebuilds `srcDoc` in a `useMemo` and assigns it directly to the iframe. Setting a new `srcdoc` on an existing iframe is a full navigation of its nested browsing context — not a DOM patch. The 200ms debounce means this fires on essentially every natural pause in typing. Nothing carries expanded/clamped toggle state or scroll position across one `srcDoc` swap to the next.

**Impact:** A poet reviewing a longer poem — scrolled down, or with a section expanded — who edits text elsewhere will see the preview jump back to the top and collapse any expanded section, every ~200ms pause in typing. This runs directly against the project's own stated goal of a real-time preview that updates "without jank."

**Direction:** Addressed by R-05.

### F-UX-02 — "Link copied" confirmation uses an insert/remove live region rather than a persistent one with changing text · **Low**

**Evidence:** `src/components/Editor.tsx:315-321` conditionally mounts a brand-new `role="status"` element rather than mutating the text content of an already-present live region.

**Impact:** Low confidence/low severity: major screen reader/browser combinations generally handle this correctly, but it's unverified by any test, and the more robust pattern is one line different.

**Direction:** Addressed by R-08.

### F-UX-03 — "Sign-in/saving unavailable right now" copy understates an indefinite, months-old state and invites a retry that cannot succeed · **Medium**

**Evidence:** `src/lib/backend-health.ts:13-14`'s `BACKEND_UNAVAILABLE_MESSAGE` ("...aren't available right now...") is shown with a "Try again" button across `Editor.tsx`, `PoemsDashboard.tsx`, and `error.tsx`. The no-backend state is disclosed as deliberate and indefinite (issues #418/#422, `docs/IMPLEMENTATION-PLAN.md` §6.3), not transient, and has now held for several months.

**Impact:** The app's own stated audience is "non-technical poets." "Right now" reads as transient and "Try again" invites an action that cannot succeed until a human re-provisions a backend — the one path where the app's own copy doesn't match reality, even though it's honest everywhere else. This finding was identified by an interrupted prior review run (see F-GOV-02) but never reached the tech-debt-filing step before that run stopped; carried forward and filed fresh here.

**Direction:** Addressed by R-03.

## Documentation (DOC)

**Strengths:** `docs/CSP-REVIEW-CHECKLIST.md` matches `src/lib/csp.ts` precisely. `docs/RELEASE-RUNBOOK.md` matches the actual workflows. `CONTRIBUTING.md` is accurate and current. Comment density in spot-checked files is consistently WHY-focused rather than restating code.

### F-DOC-01 — docs/IMPLEMENTATION-PLAN.md §7 still presents the fully-delivered W1–W16 list as "the immediate next step" · **Low**

**Evidence:** §7 item 13 (line 968) is the only item in its numbered list not struck through, and its closing sentence (lines 973-974) still calls the W-items "the immediate next step." §4's own M8/M9 section marks every W-item done.

**Impact:** Low — inert, but misleading to a reader using §7 as "what's next."

**Direction:** Already filed and refined as issue #571 — cited, not re-filed.

### F-DOC-02 — Privacy Policy's cookie claim for auth session storage doesn't match the code · **Low**

**Evidence:** `src/app/privacy/page.tsx` states Supabase "uses [a cookie] to keep you signed in." `src/lib/supabase-client.ts` passes no `auth.storage` override and there's no `@supabase/ssr` anywhere in the repo — `GoTrueClient`'s default is `globalThis.localStorage`.

**Impact:** Low — not exploitable (nonce-based CSP already closes most of the practical gap), but a factual misstatement in a trust-facing legal document.

**Direction:** Already filed and refined as issue #552 — cited, not re-filed. (Also recorded under DATA; one finding, two dimensions.)

## Governance and project health (GOV)

**Strengths:** AGENTS.md's "Governance" section is candid rather than overstating independence — it plainly states the required review is "self-review by design, not independent peer review" and discloses "no succession plan." `main` keeps a healthy merge cadence. `CODEOWNERS` lists exactly the two accounts AGENTS.md discloses as the same person. The open-issue list is mostly pipeline self-bookkeeping rather than app defects.

### F-GOV-01 — A maintainer-confirmed "obsolete" draft PR and a month-plus-stale dependency PR remain open · **Low**

**Evidence:** PR #510 (reconcile README/REQUIREMENTS with the no-backend state) opened 2026-10-07, still `DRAFT`, carries the `obsolete` label; its content is independently confirmed already shipped. PR #534 (Sentry bump) opened 2026-10-18, now `CONFLICTING`/`DIRTY`.

**Impact:** Low/pure hygiene, but a repeated data point that whatever is supposed to close stale PRs isn't reliably doing so.

**Direction:** Already filed and refined as issue #583 — cited, not re-filed.

### F-GOV-02 — An interrupted review run left an orphan branch with its tech debt already filed but no pull request ever opened, unnoticed for four days · **Medium**

**Evidence:** `origin/review/2026-11-29` exists, one commit ahead of `main` at this review's exact revision, titled "chore: snapshot work in progress before a stage cap stopped the run." Its payload is a full `reviews/project-review-2026-11-29/` dimension-review output — `review-state.json` shows all 13 dimensions `complete` but consolidation and every output document `pending` — and no PR was ever opened from it (`gh pr list --head review/2026-11-29` returns empty, including closed PRs). Despite that, issues #579–#584 were filed during that run and are open today, each correctly cross-referencing the folder — so the tech-debt-filing step ran and is doing real work in the tracker, but the review itself was never delivered as a reviewable artefact.

**Impact:** This repo's self-monitoring is otherwise unusually thorough — but nothing watches for a review run that files tech debt and then stops before opening its PR. One finding from that run (F-UX-03 above) never made it into the tracker at all, because the run died before it could be filed; it would still be sitting invisibly in that orphan folder had this review not read it directly. Rated Medium rather than Low because it is a live, currently-unaddressed instance of a pattern this repository has repeatedly needed a human to close out before (see closed issues #234, #241, #263, #369, #375, #413, #431/#432 for the established shape).

**Direction:** Addressed by R-02.

## Observability and operations (OPS)

**Strengths:** `src/lib/observability.ts`'s Sentry `dataCollectionConfig` types every collection category as a literal `Required<>` over the SDK's own option type, so a future SDK minor adding a new category fails `npm run typecheck` rather than silently defaulting to "collect." Every `captureException`/`reportSwallowedError` call site tags only opaque identifiers — no email, poem title, or poem source is ever attached, matching `docs/OBSERVABILITY-PLAN.md`/`docs/TRIAGE.md`'s stated contract exactly. `docs/TRIAGE.md`'s specific behavioural claims were checked line-for-line against the current code and are accurate. The heartbeat endpoint authenticates its cron trigger with a constant-time secret comparison. `docs/RELEASE-RUNBOOK.md`'s rollback section matches Vercel's current Instant Rollback flow.

No new OPS findings at Low severity or above this pass. The absence of a live Supabase backend in production (no backup/PITR posture) is unchanged from prior reviews and is explicitly disclosed — not re-filed. `SUPABASE_TIMEOUT_MS` (12s) was checked against Vercel's current Hobby-plan function duration limit and is not at risk of being pre-empted — recorded here only so it isn't re-investigated next time.

## Data handling and privacy (DATA)

**Strengths:** Data touched (poet emails, poem text, account metadata) is documented accurately in the Privacy Policy and `docs/PRIVACY-EXPORT-DELETE-RUNBOOK.md`, and the code matches those claims: both account-delete and account-export routes authenticate via a verified access token, the export route avoids the service-role key so RLS confines it to the caller's own rows, and account deletion is a true `on delete cascade`, verified by `rls_test.sql`. Sentry scrubbing is unusually disciplined — every automatic-collection category is explicitly turned off, and message/exception strings are truncated so a poem can't ride out in an error payload. Backup/PITR limitations are documented candidly. Test/seed fixtures use only synthetic data — no real personal data found in the repo.

No new DATA findings this pass. Two already-tracked items were re-verified rather than re-filed: issue #552 (Privacy Policy cookie claim, confirmed still accurate — see F-DOC-02) and issue #555 (export-script coverage gap, confirmed still open and accurately scoped).
