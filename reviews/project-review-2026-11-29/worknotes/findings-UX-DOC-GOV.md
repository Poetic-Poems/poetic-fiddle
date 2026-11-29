## UX — Usability and accessibility

**Strengths:** `src/lib/contrast.ts` + `contrast.test.ts` is a substantive, non-superficial regression suite: it extracts the actual hex values out of `globals.css` (light and dark `@media` blocks), the `.poem` syntax-highlight themes, and `poetic`'s own rendered CSS, then runs real WCAG relative-luminance math against AA thresholds for every token pairing — not a hand-copied snapshot, so it can't silently drift from the design tokens it guards. The `*.a11y.test.tsx` suites (`Editor.a11y.test.tsx`, `PoemsDashboard.a11y.test.tsx`, `AccountDangerZone.a11y.test.tsx`) are likewise real: they drive components into specific interaction states (per-row delete confirmation open, account-deletion dialog open, signed-in vs signed-out) before asserting `toHaveNoViolations()`. `e2e/a11y.spec.ts` (added by PR #573, merged 2026-11-16) closes the gap the 2026-10-27 review flagged as F-UX-01 (Medium — contrast coverage never reached signed-in state or the share page): it now signs in through the real form, opens the account-deletion dialog, and scans `/share/<id>`, and asserts axe-core's `color-contrast` rule actually fired (jsdom's version never does — `TD-PPpfid-26080109`). `SignInPrompt.tsx` uses a native `<dialog>` with explicit `showModal()`/focus-restore handling, labelled inputs, `role="alert"`/`role="status"` feedback, and `aria-describedby` for its password hint — good discipline carried through `Editor.tsx`/`PoemsDashboard.tsx` too (`aria-label` on icon-only delete buttons, `role="status"`/`role="alert"` on async outcomes). Internationalisation is a confirmed, documented non-goal (REQUIREMENTS.md §12.7 AC96/AC97) — not a gap. The reviewing subagent did not run `npm run test:a11y` itself (no `supabase` CLI on `PATH`, only `docker`/`npx`; out of budget to bootstrap) — judged the spec file by reading it directly instead.

### F-UX-01 — "Sign-in/saving unavailable right now" copy understates an indefinite, months-old state and invites a retry that cannot succeed · **Medium** · Effort: Small

**Evidence:** `src/lib/backend-health.ts` defines the shared string `BACKEND_UNAVAILABLE_MESSAGE = "Sign-in and saving aren't available right now. Your poem stays right here in this browser."`, shown by `Editor.tsx`'s banner, `PoemsDashboard.tsx` (both with a "Try again" button wired to `retryBackendHealth`), and `src/app/error.tsx`'s production missing-env branch (also offering a "Try again"/`reset`). Issue #418/#422 and `docs/IMPLEMENTATION-PLAN.md` §6.3 record this as a disclosed, deliberate, *indefinite* cost decision ("to be revisited if usage or cost changes", REQUIREMENTS.md AC93) — the Supabase project was deleted, not merely blipping. Today is 2026-11-29; the state has held for four-plus months.

**Impact:** The app's own stated audience is "non-technical poets." "Right now" reads as transient, and "Try again" invites an action that cannot ever succeed until a human re-provisions a backend — the copy doesn't convey duration or cause on the one path (save/share/sign-in) where the app is currently not honest about what a visitor should expect, even though it's honest and disclosed everywhere else (editor/preview, README, docs).

**Direction:** Soften "right now" to avoid implying imminent recovery, and/or drop or relabel "Try again" on this specific indefinite-unavailable path (it's legitimately useful on `error.tsx`'s generic unexpected-error branch, a different case).

## DOC — Documentation

**Strengths:** The documentation discipline four prior reviews praised still holds. `docs/CSP-REVIEW-CHECKLIST.md` matches `src/lib/csp.ts` precisely — same trigger file list, same rationale citing the exact historical incidents (#97, #119) that motivated each checklist item, 1:1 with `csp.ts`'s own inline comments. `docs/RELEASE-RUNBOOK.md` matches the actual workflows (`ci.yml`'s `changelog-rename` job, `changelog-section.yml`), and `CHANGELOG.md`'s current all-`## [Unreleased]` structure is exactly the pre-first-release state the runbook describes (no release cut yet — `package.json` is `0.1.0`; issue #570 to cut v1.0.0 is a pending owner decision, not a doc gap). `CONTRIBUTING.md` is accurate and current. Comment density in spot-checked files (`Editor.tsx`, `PoemsDashboard.tsx`, `poems-store.ts`, `src/lib/csp.ts`) runs roughly one comment per 10 lines, consistently WHY-focused (acceptance-criteria/issue pointers, non-obvious invariants) rather than restating code — matching AGENTS.md's stated house style.

### F-DOC-01 — `docs/IMPLEMENTATION-PLAN.md` §7 still presents the fully-delivered W1–W16 list as "the immediate next step" (confirmed, already tracked) · **Low** · Effort: Small

**Evidence:** §7 item 13 ("Work through W1–W16…") is the only item in the numbered list not struck through (items 1–12 are each `~~struck~~` once delivered, line 968), and the closing sentence (lines 973–974) still reads "With M0–M7 delivered and §6 resolved, **the W-items of §4 are the immediate next step**, P1 items first." But §4's own "M8/M9 — remaining work" section (lines 482–570) marks every one of W5–W16 **done**, each with its landing PR cited. Confirmed issue #571 describes this accurately, already `refined` — no correction needed.

**Impact:** Low — inert (nothing downstream parses §7 mechanically), but a reader using §7 as "what's next" is pointed at completed work. Same staleness class #549/#569 already fixed elsewhere in this file (its §4 headline).

**Direction:** As already suggested on #571 — strike item 13 and remove/replace the now-false closing sentence.

### F-DOC-02 — Privacy Policy's cookie claim for auth session storage doesn't match the code (confirmed, already tracked) · **Low** · Effort: Small

**Evidence:** `src/app/privacy/page.tsx` states Supabase "uses [a cookie] to keep you signed in." `src/lib/supabase-client.ts` calls `createClient()` with no `auth.storage` override and there's no `@supabase/ssr` anywhere in the repo — `GoTrueClient`'s default is `globalThis.localStorage`. Already filed as issue **#552** (open, `refined`, `pw::type:tech-debt`, traced to the 2026-10-27 review). Confirmed independently from the documentation-accuracy angle: a plain prose-vs-code mismatch in the one place a non-technical poet is told how their session is kept — no new filing needed.

**Impact:** Low — not exploitable (nonce-based CSP already closes most of the practical gap), but it's a factual misstatement in a trust-facing legal document.

**Direction:** As already suggested on #552 — describe browser local storage instead of a cookie.

### F-DOC-03 — `export-poet-data.mjs` has no `--help`, but its fallback usage message is adequate · Informational · Effort: n/a

**Evidence:** `node scripts/export-poet-data.mjs --help` with no env vars just falls through the missing-env-var path and prints the usage line and a warning against passing the service-role key on the command line — adequate given the script's sole real audience is the maintainer per `docs/PRIVACY-EXPORT-DELETE-RUNBOOK.md`. Not raised as a finding; recorded only because the assignment asked this script be spot-checked.

## GOV — Governance and project health

**Strengths:** AGENTS.md's "Governance" section is candid rather than overstating independence — it plainly states the required review is "self-review by design, not independent peer review" and discloses "no succession plan." `main` has kept a healthy cadence (5 merges in the week before this review), so the dependency-audit gridlock the 2026-10-27 review flagged is not currently recurring. `LICENCE` is MIT, consistent with `package.json`. `CODEOWNERS` lists exactly the two accounts AGENTS.md discloses as the same person. The open-issue list (15) is mostly pipeline self-bookkeeping rather than app defects.

### F-GOV-01 — A maintainer-confirmed "obsolete" draft PR (#510) has sat open 52 days despite three separate pipeline cycles concluding it should already be closed · **Low** · Effort: Small

**Evidence:** PR #510 opened 2026-10-07, still `DRAFT`/`CONFLICTING`, carries the `obsolete` label applied by `@Warwick-Allen` on 2026-10-11. Its thread records the pipeline concluding on three occasions (10-08, 10-11, 10-17) that it's void/superseded and "will be closed by the pipeline's own void sweep" — its content (reconcile README/REQUIREMENTS with the no-backend state) is independently confirmed already shipped via #463/#513. As of 2026-11-29 (52 days open, 43 days after the last "will be closed" comment) it remains open. This is the same PR the 2026-10-27 review flagged at 16 days; age has since more than tripled.

**Impact:** Low/pure hygiene — nothing depends on this PR's content. But it's a second data point that whatever closes "void" items for this repo isn't reliably doing so, matching what issue #485 already describes (that issue's fix is `Pullwright/agent-ops` tooling, out of this review's scope — noted only as a pointer).

**Direction:** Close PR #510 directly; treat its continued presence as corroborating evidence if #485 is ever triaged.

### F-GOV-02 — Issue tracker is majority pipeline self-bookkeeping, not app work · Informational · Effort: n/a

**Evidence:** 8 of 15 open issues (#493, #492, #485, #475, #473, #457, #517, #497) concern the pipeline's own tooling rather than poetic-fiddle's code/docs; the remainder (#571, #570, #566, #555, #554, #553, #552) are genuine, already-`refined` app-side items.

**Impact:** None directly — the app-side backlog itself is small and current (nothing stale beyond #510/F-GOV-01). Recorded per request for a one-line observation only.
