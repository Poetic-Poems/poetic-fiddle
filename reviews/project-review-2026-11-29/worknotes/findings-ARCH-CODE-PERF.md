## ARCH — Architecture and design

**Strengths:** The `app/` → `components/` → `lib/` layering is followed consistently with no drift found; `Editor.tsx`/`PoemsDashboard.tsx` are presentation, persistence/orchestration lives in `use-poem-persistence.ts`/`use-poem-crud.ts` as docs claim. Supabase client surface is deliberately split three ways (`supabase-client.ts`, `supabase-server.ts`'s anon/admin/per-token clients), each privilege level and lazy-vs-eager construction justified against a real constraint (no server `localStorage`; Vercel supplies env vars at deploy time, not `npm run build`). The `poetic` renderer boundary (`try-render-poem.ts`, `render-share.ts`, `sanitize-poem.ts`) is genuinely single-sourced per `AGENTS.md`; the one deliberate reimplementation of upstream behaviour — `poem-toggles.ts` mirroring `poetic.js`'s DOM event wiring (necessary since the preview iframe is script-sandboxed) — is paired with tests that pipe real `.poem` source through the actual pinned `renderPoem()` to catch drift (explicitly documented as the failure mode behind TD26071401/TD26071602). The migration ↔ RLS ↔ pgTAP seam (`supabase/migrations/*.sql` vs `supabase/tests/rls_test.sql`) is a standout: every security claim in the migration's comments has a matching pgTAP assertion. Spot-checked `docs/IMPLEMENTATION-PLAN.md` claims (§6.1 tag-pinned dependency, §6.2 schema/RLS, M5–M9 delivery) all matched code.

### F-ARCH-01 — `poem-toggles.ts`'s click handler reimplements upstream `poetic.js` with no versioned contract · **Low** · Effort: Medium

**Evidence:** `src/lib/poem-toggles.ts` lines 38–221 hand-reimplements `poetic.js`'s postscript-toggle/analysis/song-embed click delegation, keyed on class names/attributes copied from `poetic`'s `_poem-content.pug`. Mitigated by real-render tests (`poem-toggles.test.ts` lines 193–197, 222–353, 555–654), but this DOM contract isn't part of `poetic.d.ts`'s typed surface, so a `poetic` version bump changing a class/attribute name fails silently at the type level.

**Impact:** Low — real-render tests cover common cases, and a bump is already a deliberate reviewed edit — but no checklist (unlike `docs/CSP-REVIEW-CHECKLIST.md` for CSP) points a bumper at this specific risk.

**Direction:** Add a note (in `poem-toggles.ts` or the bump procedure) to re-run `poem-toggles.test.ts` and skim `_poem-content.pug`/`song-handlers.js`'s diff on any `poetic` bump.

### F-ARCH-02 — Supabase env-var checks have drifted in wording (corroborates #553) · **Low** · Effort: Small

**Evidence:** `supabase-server.ts`'s `getSupabaseServer` (28), `getSupabaseAdmin` (55-61), `getSupabaseForToken` (84-90) each hand-roll the same two-key check with its own message string; `getSupabaseServer`'s is now a byte-for-byte duplicate of `env-errors.ts`'s `MISSING_SUPABASE_ENV_MESSAGE`, which only `supabase-client.ts` actually imports. Confirmed issue #553's description still matches current code verbatim.

**Impact:** Low, no behavioural divergence yet, but three separate places to remember on a future edit.

**Direction:** Already tracked as #553 — no new issue; fix is the shared-helper approach #553 already proposes.

No further ARCH findings beyond these and the strengths noted.

## CODE — Code quality and maintainability

**Strengths:** `tsconfig.json` has `strict: true`; zero `: any`/`as any`/`@ts-ignore`/`@ts-expect-error` in `src/` (excluding tests). Zero `TODO`/`FIXME`/`HACK`/`XXX` markers anywhere in `src/`. I/O boundary error handling is consistently careful: `draft-storage.ts` wraps every `localStorage` call individually with documented degrade-to-no-op; every Supabase function in `poems-store.ts` has a dedicated `domainError` with poet-safe message + preserved `.cause`. `PoemsDashboard.tsx` carries a live pointer comment (lines 19-21) to parked issue #457 about its own orchestration-in-presentation debt — a model example of the AGENTS.md "Parked issues" convention.

### F-CODE-01 — `UsePoemCrudResult`/`UsePoemPersistenceResult` duplicate ~35 lines of shape (corroborates #553) · **Low** · Effort: Small

**Evidence:** `use-poem-crud.ts` lines 26-68 and `use-poem-persistence.ts` lines 27-61 declare near-identical nested shapes. Confirmed unchanged from #553's description. New observation: `usePoemPersistence`'s `return { session, ...crud }` (lines 94-97) means the runtime shape already carries everything `UsePoemCrudResult` has — the separately-declared `UsePoemPersistenceResult` type is correct only because the two are still hand-kept in sync, nothing enforces it.

**Impact:** Low — adjacent, well-commented files, but a field added to one hook's result type silently goes stale in the other's declared (not actual) shape.

**Direction:** Already tracked as #553; fix is `Omit<UsePoemCrudResult, "migrateFromDraft" | "forgetSavedPoem"> & { session: Session | null }`.

### F-CODE-02 — `useSession`'s initial `getSession()` has no rejection handling · **Low** · Effort: Small

**Evidence:** `src/lib/use-session.ts` lines 21-25: `supabase.auth.getSession().then(...)` with no `.catch`. No test exercises a rejection.

**Impact:** Unlikely (supabase-js resolves with an `error` field rather than rejecting in its normal paths), but if it ever rejects, `loading` never flips false and every consumer (`Editor.tsx`, `PoemsDashboard.tsx`) is stuck on its loading/pending state indefinitely, with nothing reported to Sentry.

**Direction:** Add `.catch` → `setLoading(false)` plus `reportSwallowedError`, matching the pattern already used in `get-shared-poem.ts`.

No further CODE findings — the large files recon flagged (`poem-toggles.test.ts`, `contrast.test.ts`, `PoemsDashboard.test.tsx`, `use-poem-persistence.test.ts`, `Editor.tsx`) are verbose-but-proportionate: long due to genuine surface area and load-bearing rationale comments or real-render test parity, not tangled control flow or duplication.

## PERF — Performance and scalability

**Strengths:** Every Supabase query in `poems-store.ts` and the account API routes is single-row-scoped, explicitly capped (`listPoems`'s `LIST_POEMS_LIMIT = 500`), or explicitly paginated (`account/export/route.ts`'s `fetchAllPoems`, paging in batches of 1000 regardless of PostgREST's row cap). No N+1 or unbounded-query patterns found beyond the one already fixed under #562. `shared-poem-cache.ts` uses Next's Data Cache (no hand-rolled unbounded cache), invalidated per-poem via cache tags. `backend-health.ts`'s probe has an explicit 3s timeout and never throws.

### F-PERF-01 — Test-suite wall time dominated by jsdom setup; Vitest perf hint unapplied · **Low** · Effort: Small

**Evidence:** 644/644 tests, ~137s wall, mostly jsdom setup; `vitest.config.ts` sets global `environment: "jsdom"` with no `pool`/`isolate` override.

**Impact:** Low, DX-only cost, not production-relevant; covered in depth under F-TEST-01 in `findings-TEST-DEPS-TOOL-CI.md`.

**Direction:** See F-TEST-01 — not duplicated further here.

No further PERF findings. Judged proportionately: low-traffic single-maintainer app, no load tests/budgets documented, none warranted at this scale — existing caps/pagination are the right level of defence, not under-engineering.
