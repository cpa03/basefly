# Issue Manager Audit — 2026-12-17 (loop2)

- **Mode**: ISSUE MANAGER MODE (Phase 0 entry decision)
- **DEFAULT_BRANCH**: `main`
- **Evaluation date**: 2026-12-17T19:34Z–19:40Z (second run today; loop1 audit: `docs/issue-manager-audit-2026-12-17.md` @ 08:03Z)
- **Skills used**: `github-workflow-automation` (workflow permission patterns, branch/PR conventions)
- **Open PRs at entry**: 0 → not PR Handler Mode
- **Open issues at entry**: 82 → ISSUE MANAGER MODE activated (all other phases stopped)
- **Baseline SHA**: `476fd2a` (merge of PR #1709, loop1 audit 2026-12-17)

## 1. Decision summary

| Step            | Result                                                     |
| --------------- | ---------------------------------------------------------- |
| 0.1 Open PRs    | None (`gh pr list --state open` → `[]`, re-checked pre-PR) |
| 0.2 Open issues | 82 → **ISSUE MANAGER MODE**                                |
| 0.3 Empty repo  | Not applicable                                             |

Permission probes (this run, token `github-actions[bot]` / `ghs_…`):

| Operation                | Timestamp (UTC) | Result                                                               |
| ------------------------ | --------------- | -------------------------------------------------------------------- |
| Read issues/PRs          | 19:34Z          | ✅ `gh issue list`, `gh issue view 496`                              |
| Label issue              | 19:34Z          | ❌ 403 — `gh issue edit 789 --add-label P2` → `addLabelsToLabelable` |
| Comment on issue         | 19:37Z          | ❌ 403 — `gh issue comment 789` → `addComment`                       |
| Close issue              | 19:37Z          | ❌ 403 — `gh issue close 496` → `addComment`                         |
| Create issue             | (not re-probed) | ❌ 403 — same `addComment`/`createIssue` surface, unchanged token    |
| Push docs (non-workflow) | 19:39Z          | ✅ this PR                                                           |
| Create PR (non-workflow) | 19:39Z          | ✅ this PR (prior: #1708, #1709)                                     |

**Root cause (third consecutive run, unchanged since 2026-12-15)**: `.github/workflows/on-pull.yml` `permissions:` still lacks `issues: write`:

```yaml
permissions:
  contents: write
  pull-requests: write
  # issues: write  ← STILL MISSING (human follow-up not applied)
  actions: read
  repository-projects: write
  id-token: write
```

The job token also lacks the `workflows` scope, so this agent **cannot** push the one-line fix to `.github/workflows/on-pull.yml` (loop1 re-confirmed rejection; workflow-file pushes are refused by GitHub App policy regardless of content). `iterate.yml`/`parallel` declares `issues: write` but is disabled and cannot be dispatched with this token (loop1 probe: 403).

**Human follow-up (unchanged)**: add `issues: write` under `permissions:` in `.github/workflows/on-pull.yml` using a token with `workflows: write` (or edit on github.com). Without it, STEPs 1–3 and administrative closes remain 403 for every `pull` workflow run.

## 2. STEP 1 — Issue normalization (analysis only; apply blocked by 403)

Contract requires exactly one category label (`bug|enhancement|feature|docs|refactor|chore|test|ci|security`) and exactly one priority (`P0|P1|P2|P3`). Fresh inventory this run (script over `gh issue list`, 19:35Z — 49 issues need at least one fix; numbers identical to loop1, no new/changed issues since 08:03Z):

| Metric                                           | Count | Issue numbers                                                                                                                                                                                |
| ------------------------------------------------ | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Total open                                       | 82    | —                                                                                                                                                                                            |
| Fully compliant (1 cat + 1 prio)                 | 33    | 708, 706, 705, 687, 685, 684, 683, 667, 666, 664, 663, 650, 613, 611, 610, 609, 590, 580, 579, 578, 521, 503, 502, 501, 500, 494, 492, 488, 487, 486, 485, 483, 480                          |
| Missing category                                 | 12    | 755, 754, 753, 752, 751, 749, 748, 744, 697, 670, 635, 595                                                                                                                                   |
| Missing priority                                 | 38    | 789, 788, 787, 786, 785, 755, 754, 753, 752, 751, 749, 748, 744, 731, 729, 728, 727, 726, 725, 724, 723, 722, 721, 720, 719, 713, 697, 668, 636, 635, 634, 632, 631, 630, 628, 595, 584, 305 |
| Multiple category labels (contract: exactly one) | 13    | 713, 688, 584, 581, 551, 550, 549, 523, 522, 515, 498, 496, 305                                                                                                                              |
| Multiple priority labels                         | 0     | —                                                                                                                                                                                            |
| Non-canonical `documentation` instead of `docs`  | 1     | 635                                                                                                                                                                                          |
| Title `[Pn]` vs label mismatch                   | 0     | —                                                                                                                                                                                            |

**Priority distribution**: P0=1, P1=9, P2=22, P3=12, NONE=38.

**Suggested category when multi-labeled** (keep most specific, drop `enhancement`):

| Issue                   | Keep       | Drop                      |
| ----------------------- | ---------- | ------------------------- |
| 713, 581, 551, 550, 549 | `test`     | `enhancement`             |
| 688, 515, 498, 496      | `security` | `enhancement`             |
| 584, 305                | `ci`       | `enhancement`             |
| 523                     | `refactor` | `enhancement`             |
| 522                     | `ci`       | `enhancement`, `refactor` |
| 635                     | `docs`     | `documentation`           |

**Suggested priority for the 38 missing** (best engineering judgment; same plan as loop1):

| Priority | Issues                                                                                                                                | Rationale                            |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| P1       | 786 (secret logging — verify/close), 728, 722, 721, 713                                                                               | security / correctness adjacent      |
| P2       | 789, 785, 755, 754, 753, 752, 751, 744, 731, 729, 727, 726, 725, 724, 723, 720, 719, 668, 636, 634, 632, 631, 630, 628, 595, 584, 305 | feature/hardening work               |
| P3       | 788, 787, 749, 748, 697, 670, 635                                                                                                     | nice-to-have / already obsolete (§5) |

Apply blocked: all mutating issue APIs return 403 this run (§1 probes).

## 3. STEP 2–3 — Duplicate detection & consolidation (apply blocked by 403)

| Cluster                | Canonical     | Duplicates / members                  | Fresh evidence (this run, 19:35–19:36Z)                               |
| ---------------------- | ------------- | ------------------------------------- | --------------------------------------------------------------------- |
| pnpm in GitHub Actions | **#305**      | #584, #595, #670, #744                | `iterate.yml` lines **72, 342** still `npm ci` — cluster valid        |
| Redis rate limiter     | **#496 (P0)** | #480                                  | Implemented (§4) → close both                                         |
| Playwright E2E         | **#501**      | #628, #724                            | `tests/e2e/` has **11** specs → largely obsolete                      |
| Auth tests             | **#549**      | #500, (epic #581)                     | `packages/auth/clerk.test.ts`, `env.test.ts`, `logger.test.ts`        |
| API router tests       | **#631**      | #725                                  | k8s/customer/stripe router test files all exist                       |
| .nvmrc                 | **#748**      | #720                                  | `.nvmrc` = `22.14.0`                                                  |
| API docs auto-gen      | **#731**      | #749                                  | Same theme; keep #731                                                 |
| Barrel exports         | **#523**      | #687, #667                            | Overlapping export-boundary work                                      |
| Bundle size            | **#708**      | #729, #751, #723                      | Related but distinct scopes; keep separate                            |
| Testing epic           | **#581**      | children #549, #550, #551, #500, #501 | Epic body indexes children; close children as done or keep as tracker |

**Consolidation plan (STEP 3)** — group into meaningful trackers when issue writes are live (no information loss; close members with cross-reference comments):

1. **Epic: CI package-manager consistency** → canonical **#305**; absorb #584, #595, #670, #744 (one root cause: npm vs pnpm in Actions).
2. **Epic: Test coverage** → canonical **#581**; absorb/close children #549, #550, #551, #500, #631, #628, #713, #724, #725, #787, #788 where evidence shows suites already exist; re-triage residual gaps into #581 body.
3. **Close obsolete singles** (evidence §5): #496, #480, #613, #720, #748, #785, #789, #786, #719, #635, #611, #666, #549, #500, #551, #631, #550, #788, #787, #713, #501/#628 (partial).

No information loss: canonical issues retain full bodies; duplicates closed with cross-references (blocked this run).

## 4. STEP 4 — REPAIR MODE (highest priority = P0 #496)

**Selection**: Only P0 on the board is **#496** `[P0][Security] Replace in-memory rate limiter with distributed store (Redis)`.

**First-hand verification this run** (executed 19:37Z, not copied from prior audits):

```
pnpm install --frozen-lockfile          → Done in 8.1s
pnpm exec vitest run packages/api/src/rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter-sync.test.ts
→ Test Files 3 passed (3) | Tests 98 passed (98) | 1.27s
```

| #   | Acceptance criterion                        | Status | Evidence (this run)                                                                             |
| --- | ------------------------------------------- | ------ | ----------------------------------------------------------------------------------------------- |
| 1   | Redis-backed rate limiter implemented       | ✅     | `packages/api/src/distributed-rate-limiter.ts` — `DistributedRateLimiter` class (ioredis)       |
| 2   | Rate limits consistent across instances     | ✅     | Shared Redis keys via `RATE_LIMIT_PREFIX`; `env.ts:57` `REDIS_URL`, `:62` `IS_REDIS_CONFIGURED` |
| 3   | Configuration via environment variables     | ✅     | `packages/common/src/config/env.ts:57,62,90` (`REDIS_URL` in required-env list)                 |
| 4   | Graceful degradation when Redis unavailable | ✅     | `distributed-rate-limiter.ts:158,165` in-memory fallback; `logger.warn` at `:96,:189,:227`      |
| 5   | Unit tests for rate limiter                 | ✅     | **98/98 passed this run** across 3 suites (19:37:02Z)                                           |
| 6   | Documentation for setup/configuration       | ✅     | `docs/redis-setup.md` cites issue #496 (line 5); `docs/DEVELOPMENT.md`; `docs/api-spec.md`      |

**Production wiring**: `packages/api/src/trpc.ts:439` `getLimiter(endpointType)` → `:443` `await limiter.checkAsync(identifier)` inside `rateLimit()` middleware (public/protected/admin procedures).

**Repair action**: All 6 ACs met → remaining action is **administrative close of #496 (and duplicate #480)** → `gh issue close 496 --comment …` → **403** (`addComment`, 19:37Z) → FAIL-SAFE (no guessed workaround). No code change required; empty repair PR not created (contract forbids speculative work).

## 5. Verified-obsolete issues (close when `issues: write` is live)

All rows re-verified first-hand this run (19:35–19:36Z):

| Issue     | Title (short)                        | Fresh evidence (this run)                                                                                 |
| --------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| #496      | P0 Redis rate limiter                | §4 — 6/6 ACs, 98/98 tests                                                                                 |
| #480      | Redis rate limiter (dup)             | Same implementation as #496                                                                               |
| #613      | Remove duplicate workflow file       | `.github/workflows/` has only `iterate.yml`, `on-pull.yml`                                                |
| #720      | Missing .nvmrc                       | `.nvmrc` = `22.14.0`                                                                                      |
| #748      | Invalid .nvmrc `20`                  | `.nvmrc` = `22.14.0`                                                                                      |
| #785      | Duplicate `next` in stripe pkg       | No `"next"` key in `packages/stripe/package.json`                                                         |
| #789      | React in dependencies not peer       | `packages/ui`: `react` only in devDependencies (line 84) + peerDependencies (line 94), not `dependencies` |
| #786      | Webhook logs partial secret          | `route.ts:161-162` hardening comment; no partial-secret logging pattern found                             |
| #719      | Missing root tsconfig                | Root `tsconfig.json` exists                                                                               |
| #635      | Missing onboarding guide             | `docs/ONBOARDING.md` exists (non-canonical `documentation` label)                                         |
| #611      | Missing not-found.tsx                | **6** `not-found.tsx` files under `apps/nextjs/src/app`                                                   |
| #666      | Missing global error boundary        | `apps/nextjs/src/app/error.tsx` exists                                                                    |
| #683      | Missing root ESLint config           | Root `.eslintrc.cjs` exists (config-inconsistency half may remain → partial)                              |
| #549      | packages/auth 0% coverage            | `clerk.test.ts`, `env.test.ts`, `logger.test.ts` exist                                                    |
| #500      | Clerk auth flow tests                | `packages/auth/clerk.test.ts` exists                                                                      |
| #551      | k8s router tests                     | `k8s.test.ts`, `k8s-router.test.ts` exist                                                                 |
| #631      | API router tests k8s/customer/stripe | All three router test files exist                                                                         |
| #550      | apps/nextjs missing from coverage    | Root `vitest.config.ts` includes `apps/nextjs`                                                            |
| #788      | No UI component tests                | **27** `*.test.tsx` under `apps/nextjs/src/components`                                                    |
| #787      | No db migration tests                | `packages/db/migrations.test.ts` exists                                                                   |
| #713      | No common utility tests              | **28** `*.test.ts` under `packages/common`                                                                |
| #501/#628 | No Playwright E2E                    | `tests/e2e/` — **11** specs → re-triage residual gaps only                                                |

**Still open and valid (spot-checked this run)**:

- **#688** — no `middleware.ts` under `apps/nextjs` (CSRF-adjacent request handling gap).
- **#305/#584/#595/#670/#744** — `iterate.yml:72,342` still `npm ci || true`.
- **#498** — `packages/api/src/trpc.ts:251,290,322`: DB role check exists (`database_role`) but still falls back to `ADMIN_EMAIL` allowlist (email-based admin RBAC not fully replaced → partial; re-triage).
- **#515** — `apps/nextjs/src/lib/csrf.ts` + `csrf.test.ts` exist and are referenced from `app/api/trpc/edge/[trpc]/route.ts` (implementation present; re-verify coverage before close).

## 6. Action log

| Timestamp (UTC)   | Action                                      | Target                                         | Result                                          |
| ----------------- | ------------------------------------------- | ---------------------------------------------- | ----------------------------------------------- |
| 2026-12-17T19:34Z | Phase 0 entry decision                      | repo cpa03/basefly                             | 0 open PRs, 82 open issues → ISSUE MANAGER MODE |
| 2026-12-17T19:34Z | Load skill `github-workflow-automation`     | `.opencode/skills/...`                         | Loaded; informs permissions/branch patterns     |
| 2026-12-17T19:34Z | Label-write probe                           | `gh issue edit 789 --add-label P2`             | **403** `addLabelsToLabelable`                  |
| 2026-12-17T19:35Z | Full issue inventory + label audit (script) | 82 issues                                      | 12 missing cat, 38 missing pri, 13 multi-cat    |
| 2026-12-17T19:35Z | Dup/obsolete spot checks                    | ~22 files/paths                                | Evidence table §5 (fresh)                       |
| 2026-12-17T19:36Z | `pnpm install --frozen-lockfile`            | workspace                                      | OK (8.1s)                                       |
| 2026-12-17T19:37Z | Rate-limiter test suites                    | 3 vitest files                                 | **98/98 passed** (1.27s)                        |
| 2026-12-17T19:37Z | AC sweep #496                               | code+env+docs+trpc wiring                      | **6/6 met**                                     |
| 2026-12-17T19:37Z | Close/comment probes                        | `gh issue close 496`, `gh issue comment 789`   | **403** both → FAIL-SAFE (documented)           |
| 2026-12-17T19:38Z | Sync to DEFAULT_BRANCH                      | `git fetch origin main`                        | HEAD == origin/main == `476fd2a`                |
| 2026-12-17T19:39Z | Audit artifact                              | `docs/issue-manager-audit-2026-12-17-loop2.md` | This file                                       |
| 2026-12-17T19:40Z | Branch + commit + push + PR                 | `docs/issue-manager-audit-2026-12-17-loop2`    | See PR (labels attempted: `docs`, `P1`)         |

## 7. Final state

**waiting for human review**

- **This PR contains only** `docs/issue-manager-audit-2026-12-17-loop2.md` (fresh permission probes, label plan, dup/consolidation plan, obsolete set, #496 6/6 evidence).
- **Human follow-up required (third run asking)**: add `issues: write` to `.github/workflows/on-pull.yml` (exact block in §1) using a token with `workflows: write` — the job App token cannot push workflow-file changes. Loop1's PR #1709 merged the earlier audit but did not include the permissions line.
- After `issues: write` lands + next scheduled `pull` run: execute §2 label plan, §3 consolidation/duplicate closes (with references), §5 obsolete closes, then #496/#480 administrative close.
- FAIL-SAFE: no issue mutations were guessed while 403 persisted; uncertainty logged here (create/close/comment/label all 403; cannot create the explanatory issue either — the contract's issue-based fail-safe is itself blocked, so this doc is the log of record).

## 8. Skills & orchestration report

| Item      | Detail                                                                                                                                                                |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Skills    | `github-workflow-automation` — workflow permissions, branch/PR conventions, queue/concurrency patterns                                                                |
| Subagents | None spawned (Phase 0 → Issue Manager path is linear permission/triage work; inventory scripted from a single `gh` dump; all evidence gathered first-hand in-session) |
| Tools     | `gh` REST/GraphQL probes, `vitest` (98/98), `pnpm install`, repo file inspection                                                                                      |
