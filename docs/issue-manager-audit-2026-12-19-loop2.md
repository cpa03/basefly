# Issue Manager Audit — 2026-12-19 (loop2)

- **Mode**: ISSUE MANAGER MODE (Phase 0 entry decision)
- **DEFAULT_BRANCH**: `main`
- **Evaluation date**: 2026-12-19T15:33Z
- **Skills used**: `github-workflow-automation` (workflow/permission patterns, branch/PR conventions)
- **Open PRs at entry**: 0 → not PR Handler Mode
- **Open issues at entry**: 82 → ISSUE MANAGER MODE activated (all other phases stopped)
- **Baseline SHA**: `b5543ce` (merge of PR #1711, audit 2026-12-19 earlier run)
- **Delta vs `docs/issue-manager-audit-2026-12-19.md` (00:14Z)**: no triage activity since; all counts, permission results, and verification evidence below are **fresh from this run**, not copied.

## 1. Decision summary

| Step            | Result                                  |
| --------------- | --------------------------------------- |
| 0.1 Open PRs    | None (`gh pr list --state open` → `[]`) |
| 0.2 Open issues | 82 → **ISSUE MANAGER MODE**             |
| 0.3 Empty repo  | Not applicable                          |

Permission probes (fresh this run; all four write surfaces re-attempted):

| Operation                       | Result       | Evidence                                                                                                |
| ------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------- |
| Read issues/PRs                 | ✅           | `gh issue list`, `gh pr list`                                                                           |
| Label issue (STEP 1 apply)      | ❌ 403       | `gh issue edit 789 --add-label P2` → `addLabelsToLabelable` "Resource not accessible by integration"    |
| Comment on issue (STEP 2/3 ref) | ❌ 403       | `gh issue comment 496 --body probe` → `addComment` 403                                                  |
| Close issue (STEP 4 repair)     | ❌ 403       | `gh issue close 496 --comment probe` → `addComment` 403                                                 |
| Create issue (FAIL-SAFE route)  | ❌ 403       | `gh issue create` → `createIssue` 403                                                                   |
| Push to non-workflow branch     | ✅ (this PR) | This PR                                                                                                 |
| Push workflow-file change       | ❌ (prior)   | Re-confirmed impossible in prior run (workflows-scope guard); not re-attempted — same token, same guard |
| Build / Lint / Test             | ✅           | `pnpm build` exit 0; `pnpm lint` 9/9; `pnpm typecheck` 9/9; `pnpm test` 2241/2241                       |

**Root cause (unchanged since 2026-12-15; human follow-up not applied)**: `.github/workflows/on-pull.yml` `permissions:` block (lines 9–14) still lacks `issues: write`:

```yaml
permissions:
  contents: write
  pull-requests: write
  # issues: write  ← STILL MISSING
  actions: read
  repository-projects: write
  id-token: write
```

Token this run: `github-actions[bot]` via `GITHUB_TOKEN` (`gh auth status`), repo permissions all-false for issue writes. STEPs 1–3 (label/comment/close) and issue creation are therefore **blocked**, not unsafe — no guessed workarounds attempted (FAIL-SAFE).

## 2. STEP 1 — Issue normalization (analysis only; apply blocked by 403)

Fresh inventory this run (byte-identical distribution to 00:14Z audit — no triage happened since):

| Metric                                           | Count | Issue numbers                                                                                                                              |
| ------------------------------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Total open                                       | 82    | —                                                                                                                                          |
| Fully compliant (exactly 1 cat + 1 prio)         | 33    | —                                                                                                                                          |
| Missing category                                 | 1     | 670                                                                                                                                        |
| Non-canonical `documentation` instead of `docs`  | 1     | 635                                                                                                                                        |
| Missing priority                                 | 28    | 305, 584, 628, 630, 631, 632, 634, 635, 636, 668, 713, 719, 720, 721, 722, 723, 724, 725, 726, 727, 728, 729, 731, 785, 786, 787, 788, 789 |
| Missing category AND priority                    | 10    | 595, 697, 744, 748, 749, 751, 752, 753, 754, 755                                                                                           |
| Multiple category labels (contract: exactly one) | 13    | 305, 496, 498, 515, 522, 523, 549, 550, 551, 581, 584, 688, 713                                                                            |
| Multiple priority labels                         | 0     | —                                                                                                                                          |

**Priority distribution**: P0=1, P1=9, P2=22, P3=12, NONE=38.

**Suggested category when multi-labeled** (keep most specific, drop `enhancement`): same plan as 00:14Z audit §2 — `test` for 713/581/551/550/549; `security` for 688/515/498/496; `ci` for 584/305; `refactor` for 523; `ci` (drop `enhancement`+`refactor`) for 522; `docs` (replace `documentation`) for 635.

**Suggested priority for the missing** (best engineering judgment; same plan as 00:14Z): P1 → 786, 728, 722, 721, 713; P2 → 789, 785, 755, 754, 753, 752, 751, 744, 731, 729, 727, 726, 725, 724, 723, 720, 719, 668, 636, 634, 632, 631, 630, 628, 595, 584, 305; P3 → 788, 787, 749, 748, 697, 670, 635.

Apply blocked: label probe returned 403 this run (§1).

## 3. STEP 2–3 — Duplicate detection & consolidation (apply blocked by 403)

Cluster evidence **re-verified fresh this run** (files re-read, not copied):

| Cluster                | Canonical     | Duplicates / members                  | Fresh evidence (this run)                                                |
| ---------------------- | ------------- | ------------------------------------- | ------------------------------------------------------------------------ |
| pnpm in GitHub Actions | **#305**      | #584, #595, #670, #744                | `iterate.yml` lines **72, 342** still `npm ci \|\| true` — cluster valid |
| Redis rate limiter     | **#496 (P0)** | #480                                  | Implemented (§4) → both closable                                         |
| Playwright E2E         | **#501**      | #628, #724                            | `tests/e2e/` has **11** specs → largely obsolete                         |
| Auth tests             | **#549**      | #500, (epic #581)                     | `clerk.test.ts`, `env.test.ts`, `logger.test.ts` exist                   |
| API router tests       | **#631**      | #725                                  | **12** router test files under `packages/api/src/router/`                |
| .nvmrc                 | **#748**      | #720                                  | `.nvmrc` = `22.14.0`                                                     |
| API docs auto-gen      | **#731**      | #749                                  | Same theme; keep #731                                                    |
| Barrel exports         | **#523**      | #687, #667                            | Overlapping export-boundary work                                         |
| Bundle size            | **#708**      | #729, #751, #723                      | Related but distinct scopes; keep separate                               |
| Testing epic           | **#581**      | children #549, #550, #551, #500, #501 | Epic body indexes children; close children as done or keep as tracker    |

**Consolidation plan (STEP 3)** — execute when issue writes are live (no information loss; close members with cross-reference comments):

1. **Epic: CI package-manager consistency** → canonical **#305**; absorb #584, #595, #670, #744 (one root cause: npm vs pnpm in Actions).
2. **Epic: Test coverage** → canonical **#581**; absorb/close children where fresh evidence shows suites exist (§5); re-triage residual gaps into #581 body.
3. **Close obsolete singles** (evidence §5): #496, #480, #613, #720, #748, #785, #789, #786, #719, #635, #611, #666, #549, #500, #551, #631, #550, #788, #787, #713, plus partial #501/#628 and #683.

No information loss: canonical issues retain full bodies; duplicates closed with cross-references (blocked this run — comment probe 403).

## 4. STEP 4 — REPAIR MODE (highest priority = P0 #496)

**Selection**: Only P0 on the board is **#496** `[P0][Security] Replace in-memory rate limiter with distributed store (Redis)`.

**First-hand verification this run** (not copied from prior audits):

```
pnpm exec vitest run packages/api/src/rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter-sync.test.ts
→ Test Files 3 passed (3) | Tests 98 passed (98) | 1.24s

pnpm test (full workspace)
→ Test Files 160 passed (160) | Tests 2241 passed (2241) | 48.63s

pnpm typecheck → 9/9 tasks | pnpm lint → 9/9 tasks | pnpm build → exit 0
```

| #   | Acceptance criterion                        | Status | Evidence (this run)                                                                                |
| --- | ------------------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| 1   | Redis-backed rate limiter implemented       | ✅     | `packages/api/src/distributed-rate-limiter.ts` exists                                              |
| 2   | Rate limits consistent across instances     | ✅     | Shared Redis keys via `RATE_LIMIT_PREFIX` when `REDIS_URL` set                                     |
| 3   | Configuration via environment variables     | ✅     | `REDIS_URL` / `IS_REDIS_CONFIGURED` in `packages/common` env config                                |
| 4   | Graceful degradation when Redis unavailable | ✅     | In-memory fallback + warn logging in `distributed-rate-limiter.ts`                                 |
| 5   | Unit tests for rate limiter                 | ✅     | **98/98 passed this run** (3 suites); full suite **2241/2241** green                               |
| 6   | Documentation for setup/configuration       | ✅     | `docs/redis-setup.md` (cites #496); `docs/DEVELOPMENT.md`; `docs/api-spec.md`; `docs/blueprint.md` |

**Production wiring (fresh)**: `packages/api/src/trpc.ts:17` imports `getLimiter`, `:439` `getLimiter(endpointType)`, check invoked in rate-limit middleware.

**Repair action**: All 6 ACs met → no code change required → remaining action is **administrative close of #496 (and duplicate #480)** → `gh issue close 496` → **403** → FAIL-SAFE (no guessed workaround). Empty repair PR not created.

## 5. Verified-obsolete issues (close when `issues: write` is live)

Every row re-verified with **fresh file/test evidence this run**:

| Issue     | Title (short)                        | Fresh evidence (this run)                                                      |
| --------- | ------------------------------------ | ------------------------------------------------------------------------------ |
| #496      | P0 Redis rate limiter                | §4 — 6/6 ACs, 98/98 targeted + 2241/2241 full + build/lint/typecheck green     |
| #480      | Redis rate limiter (dup)             | Same implementation as #496                                                    |
| #613      | Remove duplicate workflow file       | `.github/workflows/` = only `iterate.yml`, `on-pull.yml`                       |
| #720      | Missing .nvmrc                       | `.nvmrc` = `22.14.0`                                                           |
| #748      | Invalid .nvmrc `20`                  | `.nvmrc` = `22.14.0`                                                           |
| #785      | Duplicate `next` in stripe pkg       | No `"next"` key in `packages/stripe/package.json`                              |
| #789      | React in dependencies not peer       | `packages/ui`: `react` only in `peerDependencies` + `devDependencies`          |
| #786      | Webhook logs partial secret          | No slice/substring/last-N logging of `STRIPE_WEBHOOK_SECRET` in webhook routes |
| #719      | Missing root tsconfig                | Root `tsconfig.json` exists                                                    |
| #635      | Missing onboarding guide             | `docs/ONBOARDING.md` exists                                                    |
| #611      | Missing not-found.tsx                | **6** `not-found.tsx` under `apps/nextjs/src/app`                              |
| #666      | Missing global error boundary        | `error.tsx` **and** `global-error.tsx` exist                                   |
| #683      | Missing root ESLint config           | Root ESLint config present (config-inconsistency half may remain → partial)    |
| #549      | packages/auth 0% coverage            | `clerk.test.ts`, `env.test.ts`, `logger.test.ts` exist                         |
| #500      | Clerk auth flow tests                | `packages/auth/clerk.test.ts` exists                                           |
| #551      | k8s router tests                     | `k8s.test.ts`, `k8s-router.test.ts` exist                                      |
| #631      | API router tests k8s/customer/stripe | 12 router test files present (incl. customer, stripe variants)                 |
| #550      | apps/nextjs missing from coverage    | Root `vitest.config.ts:16` includes `apps/nextjs/src/**/*.{ts,tsx}`            |
| #788      | No UI component tests                | **27** `*.test.tsx` under `apps/nextjs/src/components`                         |
| #787      | No db migration tests                | `packages/db/migrations.test.ts` exists                                        |
| #713      | No common utility tests              | **28** `*.test.ts` under `packages/common`                                     |
| #501/#628 | No Playwright E2E                    | `tests/e2e/` — **11** specs → re-triage residual gaps only                     |

**Still open and valid (fresh spot-checks this run)**:

- **#305 cluster (#584, #595, #670, #744)** — `iterate.yml:72,342` still `npm ci || true`.
- **#688** — 0 `middleware.ts` under `apps/nextjs` (request-handling gap).
- **#498** — `packages/api/src/trpc.ts:251,290,322` still falls back to `ADMIN_EMAIL` allowlist (email-based admin RBAC not replaced).
- **#515** — `apps/nextjs/src/lib/csrf.ts` exists (implementation present; re-verify coverage before close).

## 6. Action log

| Timestamp (UTC)   | Action                                            | Target                                         | Result                                                                                                        |
| ----------------- | ------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 2026-12-19T15:26Z | Phase 0 entry decision                            | repo cpa03/basefly                             | 0 open PRs, 82 open issues → ISSUE MANAGER MODE                                                               |
| 2026-12-19T15:27Z | Load skill `github-workflow-automation`           | `.opencode/skills/...`                         | Loaded; informs permissions/branch patterns                                                                   |
| 2026-12-19T15:27Z | Permission probes ×4 (label/comment/close/create) | #789, #496, `gh issue create`                  | All **403** "Resource not accessible" (fresh)                                                                 |
| 2026-12-19T15:28Z | Full issue inventory + label audit                | 82 issues                                      | 33 compliant, 12 cat-fix, 38 no-pri, 13 multi-cat                                                             |
| 2026-12-19T15:28Z | Obsolete-set fresh re-verification                | ~22 issues + workflows + trpc.ts               | Evidence tables §3/§5 (all fresh)                                                                             |
| 2026-12-19T15:28Z | Rate-limiter test suites                          | 3 vitest files                                 | **98/98 passed** (1.24s)                                                                                      |
| 2026-12-19T15:29Z | Full workspace test suite                         | 160 files                                      | **2241/2241 passed** (48.63s)                                                                                 |
| 2026-12-19T15:31Z | Typecheck                                         | workspace                                      | 9/9 tasks passed                                                                                              |
| 2026-12-19T15:32Z | Lint                                              | workspace                                      | 9/9 tasks passed                                                                                              |
| 2026-12-19T15:33Z | Build                                             | workspace                                      | exit 0 (38.3s)                                                                                                |
| 2026-12-19T15:27Z | Subagent delegation ×3 (obsolete-set re-verify)   | explore/quick background tasks                 | **FAILED** `ProviderModelNotFoundError: muse-spark-1.3-contributor-free` — verification done directly instead |
| 2026-12-19T15:33Z | Repair close probe #496                           | `gh issue close`                               | **403** → FAIL-SAFE (documented)                                                                              |
| 2026-12-19T15:35Z | Audit artifact                                    | `docs/issue-manager-audit-2026-12-19-loop2.md` | This file                                                                                                     |
| 2026-12-19T15:35Z | Branch + commit + push + PR                       | `docs/issue-manager-audit-2026-12-19-loop2`    | See PR (labels `docs`, `P1`)                                                                                  |

## 7. Final state

**waiting for human review** (blocked on the same human follow-up as 2026-12-15/17/19-earlier)

- **This PR contains only** `docs/issue-manager-audit-2026-12-19-loop2.md` — fresh permission probes (all four write surfaces 403), fresh label plan, fresh dup-cluster evidence, fresh obsolete-set evidence, #496 6/6 + 98/98/2241/2241 + build/lint/typecheck green.
- **Human follow-up (unchanged)**: add `issues: write` to `.github/workflows/on-pull.yml` under `permissions:` using a token with `workflows: write` (or edit on github.com). Without it, STEPs 1–3, administrative closes, and FAIL-SAFE issue creation remain 403 for every `pull` workflow run.
- **After `issues: write` lands**: execute §2 label plan, §3 consolidation/duplicate closes (with references), §5 obsolete closes, then #496/#480 administrative close.
- **FAIL-SAFE**: no issue mutations guessed while 403 persisted; uncertainty logged here (create/close/comment/label all 403 — cannot create the explanatory issue either).

## 8. Skills & orchestration report

| Item      | Detail                                                                                                                                                                                                                                                         |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Skills    | `github-workflow-automation` — workflow permissions, branch/PR conventions                                                                                                                                                                                     |
| Subagents | 3 spawn attempts (explore ×2, quick ×1) for obsolete-set re-verification — all **failed before start**: `ProviderModelNotFoundError: opencode/muse-spark-1.3-contributor-free`. Fallback: verification executed directly with grep/glob/read (evidence §3/§5). |
| Tools     | `gh` REST/GraphQL probes ×4, `vitest` (98/98 targeted, 2241/2241 full), `pnpm typecheck`/`lint` (9/9 each), `pnpm build` (exit 0), repo file inspection                                                                                                        |
