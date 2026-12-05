# Improvement prompts

One self-contained prompt per recommendation, in priority order (severity first, then effort). Each may be pasted into a fresh AI agent session with no other context. R-02 has no prompt, since it names an owner-only action (branch deletion) rather than implementation work — see its `## Default` line in `03-recommendations.md` instead. No other ordering dependency exists between these prompts; they may be done in any order or in parallel.

## Prompt for R-01 — Clear the live cross-spawn/ws advisories now

**Bundles:** R-01 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web app,
`.poem` editor + live preview + Supabase accounts). `npm audit` on `main`
currently reports a critical advisory in `cross-spawn` (GHSA-ghv9-86vm-4v8m,
command injection on Windows when spawning batch files) and a high advisory
in `ws` (GHSA-37g9-w4hg-h9qr, memory-exhaustion DoS). Both packages are
devDependencies, reached only through the eslint/Playwright tooling chains —
confirm this yourself with `npm ls cross-spawn ws` before proceeding. Both
have a fix available via `npm audit fix` as of this writing; verify that's
still true when you run it, since advisory data changes.

The problem: the project's own dependency-audit gate
(`scripts/check-dependency-audit.mjs`) only fails a pull request on an
advisory that's new relative to `main` — since these are already on `main`,
no open PR is currently blocked by them, and the weekly tree-wide schedule
(`.github/workflows/dependency-audit.yml`, Monday 05:34 UTC) is the only
thing that will eventually surface them. Don't wait for that; fix them now.

Goal / acceptance criteria:
- `npm audit` reports zero high/critical-severity advisories (or, if one of
  these two specifically cannot be cleared without a breaking major-version
  bump, it is suppressed deliberately and visibly using the same pattern as
  the existing `braces`/GHSA-vfj7-8cjw-p6xm exception in
  `scripts/check-dependency-audit.mjs` — read that file's header comment
  first to understand the exception mechanism before reaching for it; do
  not invent a different suppression approach).
- `package-lock.json`'s diff is limited to the affected packages and their
  dependents; no unrelated dependency bumps.
- No semver-major bump to any package whose major version this repository
  pins deliberately (check `.github/dependabot.yml`'s `ignore` list first —
  `jsdom`, `typescript`, `eslint` are each held back for a documented
  reason; this fix should not touch any of them).

Constraints: don't touch any dependency outside what `npm audit fix`
actually needs to change. Don't modify `check-dependency-audit.mjs` unless
the suppression path above turns out to be necessary.

Verification: run `npm run audit` (the project's own gate, not just
`npm audit`) and confirm it reports a clean result; then run
`npm run lint && npm run typecheck && npm run format:check && npm test &&
npm run build` to confirm nothing in the toolchain regressed from the
dependency bump. All must pass before you call this done.

Work cost-consciously. This whole task suits a low-cost model tier — it's
a mechanical dependency bump with a clear verification command. If your
environment supports subagents, this task is small enough not to need
delegation at all; just do it directly and keep the diff tight.

Deliverable: a single commit/PR with a `fix(deps):` title (Conventional
Commits format) summarizing which advisories were cleared and how, plus the
verification command output.
```

## Prompt for R-03 — Fix the indefinite-outage retry messaging

**Bundles:** R-03 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web app,
`.poem` editor + live preview + Supabase accounts). Production currently has
no live Supabase backend at all — this is a disclosed, deliberate,
*indefinite* cost decision (see issues #418/#422 and
`docs/IMPLEMENTATION-PLAN.md` §6.3), not a transient outage, and it has held
for several months as of this writing.

The problem: `src/lib/backend-health.ts` defines
`BACKEND_UNAVAILABLE_MESSAGE = "Sign-in and saving aren't available right
now. Your poem stays right here in this browser."`, shown with a "Try
again" button in three places: `src/components/Editor.tsx` (two banners,
around lines 143 and 247), `src/components/PoemsDashboard.tsx` (around line
234), and `src/app/error.tsx`'s production missing-env branch (around line
31). "Right now" implies the outage is transient, and "Try again" invites
an action that cannot succeed until a human re-provisions a backend — the
one place this app's own copy doesn't match reality, even though the app is
honest about this state everywhere else (README, docs).

Goal / acceptance criteria:
- The message shown on this specific indefinite-unavailable path no longer
  implies imminent recovery.
- The "Try again" affordance is either removed from this specific path or
  clearly relabelled (e.g. something that doesn't promise success);
  `src/app/error.tsx`'s *other* branch — its generic unexpected-error case,
  which is a genuinely transient error, not this one — must keep its own
  working "Try again"/retry behaviour unchanged. Read `error.tsx` carefully
  to distinguish the two branches before editing; they currently share the
  same message constant but represent different situations.
- Existing tests that assert on this message's exact text (search for
  `BACKEND_UNAVAILABLE_MESSAGE` usage in `*.test.tsx` files) are updated to
  match the new copy, not deleted.

Constraints: this is a copy-only change plus, if you relabel/remove a
button, a small JSX change — don't touch the underlying `useBackendHealth`
retry logic itself, don't change behaviour on the genuinely-transient error
path in `error.tsx`.

Verification: `npm run typecheck && npm test` must pass; specifically
re-run the test files for `Editor.tsx`, `PoemsDashboard.tsx`, and
`error.tsx` and confirm they reflect the new copy, not stale assertions.

Work cost-consciously. This is a small, well-specified copy change —
suits a low-cost model tier; no subagent delegation needed.

Deliverable: a single commit/PR with a `fix(ux):` or `fix(copy):` title
summarizing the new message and which call site(s) changed the "Try again"
affordance.
```

## Prompt for R-04 — Extract handlePreviewClick's branches into named helpers

**Bundles:** R-04 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web app,
`.poem` editor + live preview). `src/lib/poem-toggles.ts` wires up
click-delegation behaviour for the rendered poem preview (postscript
toggles, analysis show/hide, a selector dropdown, song-embed activation,
in-page anchor links, and a protocol-gate/modified-click fallthrough for
plain links).

The problem: all of that lives in one function, `handlePreviewClick`
(roughly lines 39-209, inside the 266-line file), containing about 25 `if`
statements and a dozen distinct early-return branches, several with their
own nested try/catch for URL parsing. It's the highest-complexity single
function in the codebase. It is correct and well-tested today (see
`poem-toggles.test.ts`, 1128 lines) — this is a maintainability
improvement, not a bug fix.

Goal / acceptance criteria:
- Each of the distinct concerns currently handled inline (postscript
  toggle, analysis show, analysis hide, analysis selector, song-embed,
  in-page anchor, protocol gate, modified-click fallthrough) becomes its
  own named helper function, with `handlePreviewClick` reduced to
  inspecting the event target and dispatching to the matching helper.
- Runtime behaviour is unchanged: every existing test in
  `poem-toggles.test.ts` passes without modification. If you find a test
  that only passes because of an incidental ordering/precedence quirk in
  the original branching, preserve that same precedence in the extracted
  version rather than "fixing" it — this task is a refactor, not a
  behaviour change, and any behaviour change belongs in a separate PR with
  its own justification.

Constraints: don't change the function's public signature or how it's
wired up (`wirePoemToggles`'s call site should need no changes). Don't
touch the file's other exported functions (`evaluatePostscriptPreviews`
etc.) beyond what naturally follows from extracting helpers.

Verification: run `npx vitest run src/lib/poem-toggles.test.ts` before and
after and confirm identical pass counts; then run the full
`npm run lint && npm run typecheck && npm test` before declaring done.

Work cost-consciously. The extraction itself is mechanical (suits a
mid-cost model tier for the bulk of the work), but verifying no behavioural
drift crept in for a function this branchy is worth a careful human-level
or high-capability review pass before merging — don't skip the "did I
preserve precedence" check above.

Deliverable: a single commit/PR with a `refactor(preview):` title, the
helper functions named after the concern they handle, and the before/after
test-pass-count confirmation in the PR description.
```

## Prompt for R-05 — Preserve preview-iframe interaction state across srcDoc swaps

**Bundles:** R-05 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web app).
`src/components/PoemPreview.tsx` renders the live `.poem` preview inside a
sandboxed `<iframe srcDoc={...}>`. It recomputes `srcDoc` wholesale in a
`useMemo` keyed on `[html, css, nonce]` (around lines 35-41) every time the
debounced render output changes (`src/lib/use-poem-crud.ts`'s 200ms
debounce fires on almost every pause in typing). Assigning a new `srcdoc`
to an existing iframe is a full nested-browsing-context navigation — the
whole document unloads and reloads — not a DOM patch.

The problem: `src/lib/poem-toggles.ts`'s click handlers
(`wirePoemToggles`/`handlePreviewClick`) set interaction state directly on
the DOM inside that iframe document — `aria-expanded`, a
`postscript-expanded` attribute, `data-selected` on an analysis selector —
and `evaluatePostscriptPreviews` recomputes `.postscript-clamped` from
scratch on every fresh `load` event. None of that state, nor the iframe's
scroll position, survives a `srcDoc` swap. A poet who has scrolled down or
expanded a section, then edits text anywhere else in the source, sees the
preview jump to the top and collapse that section on the next re-render.

Goal / acceptance criteria:
- After an edit triggers a new `srcDoc`, the preview iframe's scroll
  position is restored to what it was immediately before the swap.
- Any postscript/analysis-selector expand state that was open immediately
  before the swap is reopened after the new document loads (re-derive it
  from a snapshot taken before replacing `srcDoc`, then reapply via the
  iframe's `onLoad`/`load` handler — don't try to persist it across the
  unload itself).
- A poem edit that changes rendered content near/inside an expanded section
  may legitimately change what's inside it; this task only needs to
  preserve the *open/closed* and *scroll* state, not guarantee pixel-exact
  content continuity.

Constraints: this is a change to `PoemPreview.tsx` and, if needed,
`poem-toggles.ts`'s toggle-state helpers — don't change the sandboxing/CSP
setup on the iframe, don't change the debounce timing in `use-poem-crud.ts`.
If you find the DOM-patch alternative (reserving a full `srcDoc` replacement
only for structural changes) is significantly simpler to implement
correctly than snapshot/restore, you may take that approach instead, but
justify the choice in your PR description — don't silently swap approaches
mid-implementation.

Verification: add or extend a test in `PoemPreview.test.tsx` that opens a
postscript/analysis section, triggers a content-only `srcDoc` update, and
asserts the section is still expanded and (if testable in jsdom) scroll
position is preserved; run `npm test` for the full suite afterward.

Work cost-consciously. This task requires real design judgement (snapshot
vs. patch-in-place) and touches a security-sensitive sandboxed-iframe
surface — do the implementation itself at a high-capability tier; test
scaffolding/boilerplate can be delegated to a mid-cost tier once the
approach is decided.

Deliverable: a single commit/PR with a `fix(preview):` title, a short note
in the description on which approach (snapshot/restore vs. patch-in-place)
was taken and why, plus the new/extended test.
```

## Prompt for R-06 — Narrow or document the heartbeat RPC's anon grant

**Bundles:** R-06 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web app
with a Supabase/Postgres backend). `src/app/api/heartbeat/route.ts` is a
cron-triggered endpoint that checks a `CRON_SECRET` header (via a
constant-time comparison) before calling the `bump_heartbeat()` Postgres
RPC. `supabase/migrations/20260926225141_heartbeat.sql` grants `execute` on
that function directly to the `anon` role (around line 46).

The problem: `anon` is reachable by anyone holding the public Supabase anon
key (which is meant to be public). That means anyone can call
`supabase.rpc('bump_heartbeat')` directly from a browser console or any
HTTP client, completely bypassing the route's `CRON_SECRET` check — the
route's auth check is decorative, not enforced at the data layer. Today's
impact is nil (the function only advances one timestamp row — it's
*supposed* to be callable without real authorization, since that's the
whole point of a public liveness heartbeat), but the pattern itself (a route
enforcing a check its underlying RPC doesn't) is worth closing off before
someone copies it for a less inert RPC.

Goal / acceptance criteria — pick ONE of these two outcomes, whichever you
judge is more appropriate after reading the migration and the route:
(a) Narrow the grant: revoke `execute` from `anon` and grant it instead to
    whatever role the route authenticates with (check how
    `src/app/api/heartbeat/route.ts` actually calls Supabase — likely via a
    service-role or authenticated client, not the anon client) — add a new
    migration file (never edit a migration that's already shipped) that
    does the revoke/grant.
(b) Document the choice: add a comment directly above the `grant execute
    ... to anon;` line in a new migration (or, if your tooling allows
    comments without a schema change, directly in the existing file is
    fine since it's a comment, not a schema change) explaining that the
    anon grant is deliberate, and that `CRON_SECRET` only gates HTTP-layer
    noise, not the RPC itself — so a future similarly-shaped RPC isn't
    added assuming this one's grant pattern is safe to copy by default.

Decide which by checking whether anything *other* than the route itself
currently needs to call this RPC via the anon client (e.g. check the
frontend for any direct `supabase.rpc('bump_heartbeat')` call outside the
route) — if nothing does, (a) is strictly better; if something does, (b) is
the honest fallback.

Constraints: don't touch any other migration or any other RPC's grants.

Verification: if you take approach (a), run `supabase db reset` (or the
project's `npm run test:db` path) against the local stack and confirm
`supabase/tests/heartbeat_test.sql` still passes, and manually confirm the
route itself still successfully calls the RPC end-to-end. If you take
approach (b), verification is just that the comment is in place and
accurate.

Work cost-consciously. This is a small, well-scoped task — suits a
mid-cost model tier given it touches auth/grants (don't hand off the actual
grant decision to a low-cost tier without review).

Deliverable: a single commit/PR with a `fix(security):` title if you take
approach (a), or `docs(security):` if you take approach (b), explaining the
reasoning either way.
```

## Prompt for R-07 — Add a render-seam test across the preview/SSR paths

**Bundles:** R-07 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web
app). It has two separate call sites that render `.poem` source to HTML
using the `poetic` package's `renderPoem()` function (from `poetic/browser`):
`src/lib/try-render-poem.ts` (used by the live, in-browser preview) and
`src/lib/render-share.ts` (used server-side to render a shared poem's
public `/share/<id>` page). Both currently call `renderPoem()` the same way
(no options object) and both post-process the result through the same
shared `POEM_SANITIZE_CONFIG` (`src/lib/sanitize-poem.ts`) and
`EMBED_ALLOWED_HOSTS` (`src/lib/embed-hosts.ts`).

The problem: no test currently exercises both call sites against the same
input and asserts they agree. Each side's existing test file
(`*.test.ts` next to each) only checks its own call site against its own
fixtures. This means a future change — someone passing an option to one
call site but not the other, or a `poetic` package bump that changes
`renderPoem()`'s output in a way only one side's fixtures happen to
exercise — could make the live preview and the shared page disagree on
what the same poem looks like, with nothing catching it before a user
noticed.

Goal / acceptance criteria: one new (or extended) test runs the same
`.poem` source fixture through both `tryRenderPoem()` (or whatever
`try-render-poem.ts` exports) and the share-rendering function in
`render-share.ts`, then asserts the underlying rendered poem markup matches
between the two — "modulo the deliberate embed-activation difference"
means: if the two paths intentionally differ in whether embeds are
activated/rendered (check this before writing the assertion — read both
files to confirm whether such a difference exists and what it is), the test
should account for that specific, intentional difference rather than
failing on it or silently ignoring a real divergence elsewhere.

Constraints: this is a test-only change. Don't modify
`try-render-poem.ts`, `render-share.ts`, or any shared config file they
both use, unless you discover while writing the test that they've already
silently diverged — in which case, stop, don't try to fix the divergence
yourself, and report it instead (back to whoever is tracking this
repository's recommendations) rather than guessing at which side is
"correct."

Verification: `npx vitest run` on the new/extended test file, plus the full
`npm test` to confirm nothing else broke.

Work cost-consciously. This whole task suits a low-cost model tier — it's
a well-specified test addition with a clear pass/fail criterion.

Deliverable: a single commit/PR with a `test(render):` title, describing
which fixture(s) were used and confirming the two paths render matching
output.
```

## Prompt for R-08 — Make the "link copied" status announcement unambiguous

**Bundles:** R-08 only · **Run after:** no prerequisites

```text
You're working in the poetic-fiddle repository (Next.js/TypeScript web
app). `src/components/Editor.tsx` (around lines 315-321) shows a "link
copied to clipboard" confirmation by conditionally mounting a brand-new
element: `{linkCopied && (<span role="status" aria-label="Link copied to
clipboard" className="sr-only" />)}`. This relies on screen readers
announcing a *newly-inserted* node inside an implicit `aria-live` region,
which is less consistently supported across screen-reader/browser
combinations than the more conventional pattern of mutating the text
content of an already-present live region.

The problem is low-severity and currently unverified either way (no test in
the suite checks live-region announcement timing, and this may already work
correctly in practice) — this is a robustness improvement, not a confirmed
bug.

Goal / acceptance criteria: the "link copied" confirmation is implemented
as a permanently-rendered `role="status"` element whose text content is
set when the link is copied and cleared after a timeout (match whatever
auto-dismiss duration — if any — the current `linkCopied` state uses; check
how `linkCopied` is currently set/cleared in `use-poem-crud.ts` or wherever
it lives before changing the mechanism), rather than being mounted and
unmounted.

Constraints: keep the same accessible name/announced text as today, don't
change the visual (`sr-only`) presentation, don't change *when* the
copy-to-clipboard action itself fires.

Verification: update `Editor.share.test.tsx` (around lines 193-197, which
currently asserts the element exists once mounted) to assert the
permanently-present node's text content changes appropriately instead;
run `npx vitest run src/components/Editor.share.test.tsx` and the full
`npm test`.

Work cost-consciously. This whole task suits a low-cost model tier — a
small, well-specified DOM-structure change with a clear test update.

Deliverable: a single commit/PR with a `fix(a11y):` title.
```
