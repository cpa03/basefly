# Issue Manager Audit — 2026-12-10

**Evaluation date**: 2026-12-10 08:40–09:05 UTC
**Default branch**: `main` @ `f34c3c6` (work branch cut from `origin/main` @ `f34c3c6`)
**Token**: `github-actions[bot]` GITHUB_TOKEN (GitHub App — no `issues: write`, no `workflows` scope)

---

## 1. Active Phase Name

**Phase 0 → ISSUE MANAGER MODE** (entry only).

Phase order respected: no Phase 1/2/3 work ran. Step 0.1 found **0 open PRs**; Step 0.2 found **82 open issues** → ISSUE MANAGER MODE exclusively.

---

## 2. Decision Summary (why this phase ran)

| Decision point                  | Observation                                                                                                           | Action                                                                                          |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Step 0.1 — open PRs             | `gh pr list --state open` → **0 PRs**                                                                                 | Skip PR HANDLER MODE                                                                            |
| Step 0.2 — open issues          | **82 open issues**                                                                                                    | Enter ISSUE MANAGER MODE; Phases 1–3 stopped                                                    |
| Step 1 labels                   | Fresh computation: **33/82 compliant**; 49 need changes (38 missing priority, 12 missing category, 13 multi-category) | Plan carried forward (§4); **writes 403** (fresh probes)                                        |
| Step 2 duplicates               | 10 semantic clusters re-confirmed against live issue list (all cluster members still open)                            | Canonical selection carried forward (§5); **closes 403**                                        |
| Step 3 consolidate              | Similar small issues grouped per carried-forward plan; no information lost                                            | Plans preserved (§5); **writes 403**                                                            |
| Step 4 selection                | Highest priority = **P0 #496** (in-memory rate limiter → Redis)                                                       | Fresh 6/6 acceptance re-verification → **shipped on `main`**, full suite green (§6.2)           |
| Step 4 repair (residual defect) | Only genuine open code defect found: `iterate.yml` npm-in-CI cluster (#305/#584/#595/#670/#744)                       | **Fix implemented + verified locally**; push **REJECTED** (verbatim §7); patch preserved (§6.4) |
| Capability probes               | createIssue / addLabels / addComment / REST PATCH / REST comment → all **403**; workflow-file push → **REJECTED**     | Documented §7                                                                                   |

**Skills used**: `github-workflow-automation` (loaded — permission model informed the capability probes; `on-pull.yml` pnpm pattern used as the fix template for `iterate.yml`).

**Subagents used**: none. All work was sequential issue-mode verification against live GitHub state; parallel exploration would have duplicated the fresh scripts and file checks run directly.

---

## 3. Action Log

| Timestamp (UTC) | Action                                          | Target                                                       | Result                                                                    |
| --------------- | ----------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------- |
| 08:40           | `gh repo view` — detect default branch          | repo                                                         | `main` confirmed                                                          |
| 08:40           | `gh pr list --state open`                       | repo                                                         | **0 open PRs**                                                            |
| 08:40           | `gh issue list --state open`                    | repo                                                         | **82 open issues**                                                        |
| 08:41           | Fresh probe: `gh issue edit 789 --add-label P2` | issue 789                                                    | **403** `addLabelsToLabelable`                                            |
| 08:42           | Fresh probe: `gh issue comment 789`             | issue 789                                                    | **403** `addComment`                                                      |
| 08:42           | Fresh probe: `gh issue create`                  | repo                                                         | **403** `createIssue`                                                     |
| 08:43           | Fresh probe: REST `PATCH /issues/789`           | issue 789                                                    | **403** `Resource not accessible by integration`                          |
| 08:43           | Fresh probe: REST `POST /issues/789/comments`   | issue 789                                                    | **403**                                                                   |
| 08:43           | `gh api user` / `gh auth status`                | token                                                        | `github-actions[bot]` GITHUB_TOKEN; `.permissions` all `false`            |
| 08:44           | `git fetch` + `git push --dry-run`              | origin/main                                                  | both **OK** (git transport allowed)                                       |
| 08:45           | Load skill `github-workflow-automation`         | `.opencode/skills/`                                          | loaded                                                                    |
| 08:46           | Step 1 label script (82 issues)                 | open issues                                                  | 33 compliant / 49 plan rows (§4) — **identical to 2026-12-09 loop2 plan** |
| 08:47           | Step 2/3 cluster re-confirmation                | open issues                                                  | 10 clusters, all members open (§5)                                        |
| 08:47           | Step 4 — verify P0 #496                         | `distributed-rate-limiter.ts`, `trpc.ts`, env, compose       | **6/6 shipped** (§6.2)                                                    |
| 08:48           | Verify P1 peers fresh                           | CSRF, RBAC, k8s/auth/customer/stripe tests, e2e, env, RBAC   | all **shipped** (§6.3)                                                    |
| 08:49           | `pnpm install --frozen-lockfile`                | workspace                                                    | OK (warm store, 5.8s)                                                     |
| 08:50           | `pnpm typecheck`                                | workspace                                                    | **EXIT 0** (turbo 9/9)                                                    |
| 08:50           | `pnpm lint`                                     | workspace                                                    | **EXIT 0** (turbo 9/9)                                                    |
| 08:51           | `pnpm test`                                     | workspace                                                    | **160 files / 2241 tests passed**, EXIT 0                                 |
| 08:51           | `pnpm build`                                    | workspace                                                    | **EXIT 0**                                                                |
| 08:52           | Implement iterate.yml pnpm fix                  | `.github/workflows/iterate.yml`                              | +14/−4; `npm ci`/`package-lock`/`~/.npm` references eliminated            |
| 08:53           | `pnpm qa:ci-validate`                           | workflows                                                    | ✅ All workflow files are valid                                           |
| 08:53           | Commit (pre-commit `dx:quick` + tests green)    | `ci/pnpm-iterate-2026-12-10` → `73767ed`                     | committed                                                                 |
| 08:54           | Push probe (workflow-file change)               | `ci/pnpm-iterate-2026-12-10`                                 | **REJECTED** — verbatim in §7                                             |
| 08:56           | Generate `git format-patch -1`                  | fix commit                                                   | 69-line patch                                                             |
| 08:57           | `git apply --check` patch vs `origin/main`      | patch                                                        | **OK (exit 0)**                                                           |
| 08:59           | Create audit branch from synced `origin/main`   | `docs/issue-manager-audit-2026-12-10`                        | created @ `f34c3c6`                                                       |
| 08:59           | Preserve fresh patch                            | `docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch` | `git apply --check` **OK**                                                |
| 09:05           | Write audit doc                                 | `docs/issue-manager-audit-2026-12-10.md`                     | this file                                                                 |

---

## 4. Step 1 — Issue Normalization (READ-ONLY: writes are 403)

Contract: exactly one category (`bug|enhancement|feature|docs|refactor|chore|test|ci|security`) and exactly one priority (`P0|P1|P2|P3`).

**Fresh result: 33/82 compliant. 49 issues need label changes — all blocked by 403.** Set-level output is identical to the 2026-12-09 loop2 plan (recomputed, not copied).

### 4.1 Missing priority (38 issues)

`305, 584, 595, 628, 630, 631, 632, 634, 635, 636, 668, 697, 713, 719, 720, 721, 722, 723, 724, 725, 726, 727, 728, 729, 731, 744, 748, 749, 751, 752, 753, 754, 755, 785, 786, 787, 788, 789`

### 4.2 Missing category (12 issues)

`595, 635, 670, 697, 744, 748, 749, 751, 752, 753, 754, 755`

### 4.3 Multi-category violations — reduce to exactly one (13 issues)

`305, 496, 498, 515, 522, 523, 549, 550, 551, 581, 584, 688, 713`

### 4.4 Full 49-row plan (pending write access)

Carried forward from `docs/issue-manager-audit-2026-12-09-loop2.md` §4.4; input sets re-verified identical this loop.

| #   | Current cats            | Current pris | Add cat     | Add pri | Drop cats            | Title                                                                        |
| --- | ----------------------- | ------------ | ----------- | ------- | -------------------- | ---------------------------------------------------------------------------- |
| 305 | ci,enhancement          | —            | —           | P3      | enhancement          | ci: standardize workflows to use pnpm consistently                           |
| 496 | enhancement,security    | P0           | —           | —       | enhancement          | [P0][Security] Replace in-memory rate limiter with distributed store (Redis) |
| 498 | enhancement,security    | P1           | —           | —       | enhancement          | [P1][Security] Replace email-based admin RBAC with role-based access control |
| 515 | enhancement,security    | P1           | —           | —       | enhancement          | [P1][Security] Add CSRF protection for form submissions                      |
| 522 | ci,enhancement,refactor | P3           | —           | —       | enhancement,refactor | [P3][CI] Add deployment workflow for Vercel                                  |
| 523 | enhancement,refactor    | P3           | —           | —       | enhancement          | [P3][Architecture] Audit and optimize barrel exports for tree-shaking        |
| 549 | enhancement,test        | P1           | —           | —       | enhancement          | [P1][Testing] Add tests for packages/auth module (0% coverage)               |
| 550 | enhancement,test        | P1           | —           | —       | enhancement          | [P1][Testing] Include apps/nextjs in test coverage configuration             |
| 551 | enhancement,test        | P1           | —           | —       | enhancement          | [P1][Testing] Add tests for k8s router (core business logic)                 |
| 581 | enhancement,test        | P1           | —           | —       | enhancement          | [P1][Testing] Consolidate testing infrastructure improvements                |
| 584 | ci,enhancement          | —            | —           | P3      | enhancement          | ci: Fix remaining pnpm inconsistencies in GitHub Actions workflows           |
| 595 | —                       | —            | ci          | P3      | —                    | [platform-engineer] GitHub Actions workflows use npm instead of pnpm         |
| 628 | enhancement             | —            | —           | P3      | —                    | [QA] Implement E2E testing with Playwright                                   |
| 630 | enhancement             | —            | —           | P3      | —                    | [DX] Enhance pre-commit hooks with typecheck and test                        |
| 631 | enhancement             | —            | —           | P3      | —                    | [QA] Add API router tests for k8s, customer, and stripe routers              |
| 632 | security                | —            | —           | P1      | —                    | [Security] Audit error logging for sensitive data leakage                    |
| 634 | enhancement             | —            | —           | P3      | —                    | [DX] Audit and enforce TypeScript strictness across packages                 |
| 635 | —                       | —            | docs        | P3      | —                    | [Docs] Create developer onboarding guide                                     |
| 636 | enhancement             | —            | —           | P3      | —                    | [Innovation] Add ISR caching for dashboard data                              |
| 668 | enhancement             | —            | —           | P3      | —                    | [Innovation] AI-Native: Cluster diagnostics with AI assistance               |
| 670 | —                       | P3           | ci          | —       | —                    | [DX] Fix iterate.yml to use pnpm instead of npm                              |
| 688 | enhancement,security    | P2           | —           | —       | enhancement          | [Security] Create Next.js middleware.ts for enhanced request handling        |
| 697 | —                       | —            | docs        | P3      | —                    | Fix corrupted text formatting in documentation files                         |
| 713 | enhancement,test        | —            | —           | P3      | enhancement          | [QA] Add unit tests for packages/common utility modules                      |
| 719 | enhancement             | —            | —           | P2      | —                    | [Architecture] Missing root-level TypeScript configuration                   |
| 720 | enhancement             | —            | —           | P2      | —                    | [DX] Missing .nvmrc for Node.js version consistency                          |
| 721 | security                | —            | —           | P1      | —                    | [Security] Add explicit authorization checks beyond authentication           |
| 722 | security                | —            | —           | P1      | —                    | [Security] Add environment variable validation at startup                    |
| 723 | enhancement             | —            | —           | P2      | —                    | [Frontend] High number of client components affecting bundle size            |
| 724 | test                    | —            | —           | P3      | —                    | [Testing] Missing e2e test coverage for critical flows                       |
| 725 | test                    | —            | —           | P3      | —                    | [Testing] Add integration tests for API routers                              |
| 726 | ci                      | —            | —           | P3      | —                    | [DX] Add dependency consistency checking to CI                               |
| 727 | enhancement             | —            | —           | P3      | —                    | [Innovation] AI-Powered Code Review Automation                               |
| 728 | security                | —            | —           | P1      | —                    | [Security] Add security scanning workflows to CI                             |
| 729 | enhancement             | —            | —           | P3      | —                    | [Testing] Add bundle size regression testing                                 |
| 731 | enhancement             | —            | —           | P3      | —                    | [Innovation] Auto-generate API documentation from tRPC routers               |
| 744 | —                       | —            | ci          | P3      | —                    | fix(ci): pnpm consistency in iterate.yml - Issue                             |
| 748 | —                       | —            | chore       | P2      | —                    | [DX] .nvmrc contains invalid value '20' instead of valid Node.js version     |
| 749 | —                       | —            | test        | P3      | —                    | [Innovation] Add AI-powered API endpoint testing and documentation generator |
| 751 | —                       | —            | enhancement | P2      | —                    | [Performance] Optimize tRPC router bundle size with code splitting           |
| 752 | —                       | —            | enhancement | P3      | —                    | [DX] Create unified CLI output utilities for consistent console formatting   |
| 753 | —                       | —            | enhancement | P2      | —                    | [Frontend] Implement route-based code splitting for dashboard pages          |
| 754 | —                       | —            | test        | P3      | —                    | [QA] Add integration tests for Stripe webhook idempotency                    |
| 755 | —                       | —            | enhancement | P2      | —                    | [Database] Add composite index for customer subscription queries             |
| 785 | bug                     | —            | —           | P2      | —                    | [Architecture] Fix duplicate next dependency in packages/stripe/package.json |
| 786 | security                | —            | —           | P1      | —                    | [Security] Stripe webhook logs partial secret                                |
| 787 | test                    | —            | —           | P3      | —                    | [Testing] Add unit tests for packages/db migrations and schema               |
| 788 | test                    | —            | —           | P3      | —                    | [Testing] Add unit tests for critical UI components in apps/nextjs           |
| 789 | enhancement             | —            | —           | P3      | —                    | [Architecture] Add peerDependencies for React in packages/ui                 |

---

## 5. Step 2/3 — Duplicate Detection & Consolidation (READ-ONLY)

All cluster members confirmed still open against the live 82-issue list this loop.

| Cluster                  | Issues                            | Canonical | Plan                                                                                             |
| ------------------------ | --------------------------------- | --------- | ------------------------------------------------------------------------------------------------ |
| pnpm-in-CI               | **305, 584, 595, 670, 744**       | #305      | Close 584/595/670/744 → #305. **Fix now implemented — see §6.4 (push-blocked, patch preserved)** |
| Distributed rate limiter | **496 (P0), 480 (P1)**            | #496      | Close #480 → #496; both shipped (§6.2).                                                          |
| .nvmrc                   | **720, 748**                      | #748      | Close #720 → #748; both shipped (`.nvmrc` = `22.14.0`).                                          |
| Testing umbrella         | **581** ⊃ 549, 550, 551, 500, 501 | #581      | Close children → #581 after verifying each child shipped (all shipped §6.3).                     |
| E2E Playwright           | **628, 501, 724**                 | #501      | Close 628/724 → #501; `tests/e2e/` has 11 specs.                                                 |
| Auth/RBAC security       | **498, 721**                      | #498      | Close #721 → #498; `authorization.ts` + `rbac.test.ts` shipped.                                  |
| Barrel exports           | **687, 523, 667**                 | #667      | Close 687/523 → #667; `docs/export-boundaries.md` exists.                                        |
| API docs generation      | **731, 749, 503**                 | #731      | Close 749/503 → #731; `openapi.ts` + `docs-generator.ts` exist.                                  |
| Bundle size              | **708, 729**                      | #729      | Close #708 → #729; `size-limit` configured in `apps/nextjs` (`size:check` script verified).      |
| Observability            | **486, 580**                      | #486      | Keep both open (OTel shipped in instrumentation; Sentry partial).                                |

**Consolidation rule**: do not lose issue body content — when write access exists, close with reference to canonical and paste unique acceptance criteria into the canonical body.

---

## 6. Step 4 — Repair: P0 #496 (and residual defect)

### 6.1 Selection

Highest priority open issue = **#496 P0** (security). No other P0 open.

### 6.2 #496 acceptance criteria — 6/6 SHIPPED on `main` (fresh re-verification)

| #   | Criterion                                   | Evidence this loop                                                                                          |
| --- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 1   | Redis-backed rate limiter implemented       | `packages/api/src/distributed-rate-limiter.ts` (`DistributedRateLimiter`, `SyncRateLimiter`, ioredis)       |
| 2   | Rate limits consistent across instances     | Sliding window via Redis; `trpc.ts` L17 imports `getLimiter`, L439 `getLimiter(endpointType)`               |
| 3   | Configuration via environment variables     | `.env.example` — 7 `REDIS_URL`/`RATE_LIMIT` matches                                                         |
| 4   | Graceful degradation when Redis unavailable | `IS_REDIS_CONFIGURED` + `InMemoryRateLimiter` fallback (L48–50, L158–200 "using in-memory fallback")        |
| 5   | Unit tests for rate limiter                 | `distributed-rate-limiter.test.ts`, `distributed-rate-limiter-sync.test.ts`, `rate-limiter.test.ts` — green |
| 6   | Documentation for setup/configuration       | `.env.example` Redis block; `docker-compose.yml` Redis service (L31, L56, L93)                              |

**No code change required for #496.** Full suite re-run this loop: typecheck 0, lint 0, **2241/2241 tests passed**, build 0.

### 6.3 High-priority peers — shipped (fresh spot-checks this loop)

| Issue                        | Status  | Evidence this loop                                                                       |
| ---------------------------- | ------- | ---------------------------------------------------------------------------------------- |
| #498 P1 RBAC                 | SHIPPED | `packages/api/src/authorization.ts`, `rbac.test.ts`                                      |
| #515 P1 CSRF                 | SHIPPED | `csrfProtection` middleware in `packages/api/src/trpc.ts` (L93–104)                      |
| #480 P1 rate limiter         | SHIPPED | duplicate of #496 — same distributed module                                              |
| #549/#500 P1 auth tests      | SHIPPED | `packages/auth/clerk.test.ts`, `env.test.ts`, `logger.test.ts`                           |
| #550 P1 coverage             | SHIPPED | `vitest.config.ts` L16 `include: packages/**, apps/nextjs/src/**`                        |
| #551 P1 k8s tests            | SHIPPED | `packages/api/src/router/k8s.test.ts`, `k8s-router.test.ts`                              |
| #581 P1 test umbrella        | SHIPPED | children shipped (incl. `packages/api/src/router/{customer,stripe}*.test.ts`)            |
| #501/#628/#724 e2e           | SHIPPED | 11 specs under `tests/e2e/`                                                              |
| #786 security secret log     | SHIPPED | webhook route L160–163: "Do NOT log raw error… safeSerializeError will redact"           |
| #722 security env validation | SHIPPED | `initEnvValidation()` called in `apps/nextjs/src/instrumentation.ts` L20                 |
| #632 security logging audit  | SHIPPED | `packages/api/src/sensitive-data-logging.test.ts`                                        |
| #785 bug dup next            | SHIPPED | `packages/stripe/package.json` — exactly 1 `next` dependency                             |
| #789 peerDeps                | SHIPPED | `packages/ui` `peerDependencies` = `{next, react, react-dom}`                            |
| #719/#720/#748/#611/#729     | SHIPPED | root `tsconfig.json`, `.nvmrc`=`22.14.0`, `not-found.tsx`, `size:check` in `apps/nextjs` |

### 6.4 Residual genuine defect: pnpm-in-CI cluster — FIX IMPLEMENTED, PUSH-BLOCKED

Cluster **#305/#584/#595/#670/#744**. `.github/workflows/iterate.yml` was the only workflow still using npm (issues' references to `on-pull.yml` npm usage and to `paratterate.yml` are stale — `on-pull.yml` is fully pnpm-migrated; `paratterate.yml` does not exist).

**Changes made on branch `ci/pnpm-iterate-2026-12-10` (commit `73767ed`, +14/−4):**

1. Architect job L72 & Fixer job: `npm ci || true` → `pnpm install --frozen-lockfile || true`
2. Cache path `~/.npm` → `~/.pnpm-store`
3. Cache key `hashFiles('**/package-lock.json')` → `hashFiles('pnpm-lock.yaml')`
4. Added `pnpm/action-setup@v6` (`run_install: false`) before `setup-node` in both jobs (without it `pnpm` may be absent on the runner — mirrors `on-pull.yml`)
5. Added `cache: 'pnpm'` to both `setup-node` steps (per `docs/ci-cd.md` recommended pattern and issue #305)

**Verification (all green):**

- `pnpm qa:ci-validate` → ✅ All workflow files are valid
- `grep -n "npm ci\|package-lock\|~/.npm" .github/workflows/*.yml` → no matches
- Full suite: typecheck 0 / lint 0 / **2241 tests passed** / build 0
- Pre-push hook `dx:quick`: typecheck 9/9 + lint 9/9 green

**Push result: REJECTED** — verbatim in §7. Branch retained locally; **patch preserved and verified**:

```bash
git apply --check docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch   # exit 0 on main @ f34c3c6
git am docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch              # apply + commit
```

> The older `docs/patches/fix-pnpm-consistency-iterate-744.patch` **no longer applies** to current `main` (context drift, verified `git apply --check` fails). The 2026-12-10 patch is authoritative and supersedes it.

---

## 7. Capability Matrix (fresh probes, this loop)

| Capability                                               | Result                                                                                                                                 |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `gh issue edit --add-label`                              | **403** `Resource not accessible by integration (addLabelsToLabelable)`                                                                |
| `gh issue comment`                                       | **403** `addComment`                                                                                                                   |
| `gh issue create`                                        | **403** `createIssue`                                                                                                                  |
| REST `PATCH /issues/:n` (label update)                   | **403** `not accessible by integration`                                                                                                |
| REST `POST /issues/:n/comments`                          | **403**                                                                                                                                |
| `gh api user` (auth identity)                            | **403** (integration token — expected)                                                                                                 |
| Token `.permissions`                                     | `admin/maintain/pull/push/triage = false`                                                                                              |
| `git fetch` / `git push --dry-run`                       | **ALLOWED**                                                                                                                            |
| Workflow-file git push (`.github/workflows/iterate.yml`) | **REJECTED**: `refusing to allow a GitHub App to create or update workflow .github/workflows/iterate.yml without workflows permission` |
| `gh pr create`                                           | exercised by this audit PR (see PR)                                                                                                    |
| Token                                                    | `github-actions[bot]` GITHUB_TOKEN                                                                                                     |

---

## 8. Final state

**idle — blocked on GitHub App permissions**

| Item                             | State                                                                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Audit branch                     | `docs/issue-manager-audit-2026-12-10` from `origin/main` @ `f34c3c6` (this PR)                                             |
| Fix branch                       | `ci/pnpm-iterate-2026-12-10` @ `73767ed` — **cannot be pushed** (workflows permission); patch preserved in `docs/patches/` |
| Open PRs                         | 0 before this PR                                                                                                           |
| Open issues                      | **82** (unchanged — issue API writes 403)                                                                                  |
| Issue **#496** (P0, 6/6 shipped) | **still OPEN** — close/comment/PATCH all 403                                                                               |
| pnpm-in-CI cluster (#305 et al.) | **fix ready, patch applies clean on main**, push-blocked                                                                   |
| Suite health (main @ `f34c3c6`)  | typecheck ✅ lint ✅ 2241/2241 tests ✅ build ✅                                                                           |

Blockers requiring human/GitHub App permission changes:

1. **`issues: write`** — Steps 1–3 label/close plans, #496 closure, and Phase 1–3 issue creation cannot execute until granted.
2. **`workflows` scope** — iterate.yml pnpm fix cannot push until granted (patch ready: `docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch`).

Note for next loop: `Closes #N` in a PR body did **not** auto-close issues when merged via `gh pr merge --admin` with this App token (confirmed 2026-12-09). Prefer an explicit close once `issues: write` exists.

---

## 9. Actionable next steps for a privileged operator

1. Grant App `issues: write` → run the 49-row label plan (§4.4), then close duplicate clusters (§5), then close all shipped issues in §6.2/§6.3 with evidence comments.
2. Grant App `workflows` → push branch `ci/pnpm-iterate-2026-12-10` (or `git am docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch`) and merge; closes #305/#584/#595/#670/#744.
3. Superseded artifact: delete or archive `docs/patches/fix-pnpm-consistency-iterate-744.patch` once the fresh patch lands (it no longer applies to `main`).
