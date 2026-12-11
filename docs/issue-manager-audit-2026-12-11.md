# Issue Manager Audit — 2026-12-11

**Evaluation date**: 2026-12-11 18:50–19:05 UTC
**Default branch**: `main` @ `271a139` (work branch cut from `origin/main` @ `271a139`)
**Token**: `github-actions[bot]` GITHUB_TOKEN (GitHub App — no `issues: write`, no `workflows` scope)

---

## 1. Active Phase Name

**Phase 0 → ISSUE MANAGER MODE** (entry only).

Phase order respected: no Phase 1/2/3 work ran. Step 0.1 found **0 open PRs**; Step 0.2 found **82 open issues** → ISSUE MANAGER MODE exclusively.

---

## 2. Decision Summary (why this phase ran)

| Decision point                  | Observation                                                                                                           | Action                                                                                         |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Step 0.1 — open PRs             | `gh pr list --state open` → \*\*0 PRs`                                                                                | Skip PR HANDLER MODE                                                                           |
| Step 0.2 — open issues          | **82 open issues**                                                                                                    | Enter ISSUE MANAGER MODE; Phases 1–3 stopped                                                   |
| Step 1 labels                   | Fresh computation: **33/82 compliant**; 49 need changes (38 missing priority, 12 missing category, 13 multi-category) | Plan recomputed (§4); **writes 403** (fresh probes this loop)                                  |
| Step 2 duplicates               | 10 semantic clusters re-confirmed against live issue list (all cluster members still open)                            | Canonical selection re-confirmed (§5); **closes 403**                                          |
| Step 3 consolidate              | Similar small issues grouped per re-confirmed plan; no information lost                                               | Plans preserved (§5); **writes 403**                                                           |
| Step 4 selection                | Highest priority = **P0 #496** (in-memory rate limiter → Redis)                                                       | Fresh 6/6 acceptance re-verification → **shipped on `main`**, full suite green (§6.2)          |
| Step 4 repair (residual defect) | Only genuine open code defect found: `iterate.yml` npm-in-CI cluster (#305/#584/#595/#670/#744)                       | **Fix re-applied + verified locally**; push **REJECTED** (verbatim §7); patch preserved (§6.4) |
| Capability probes               | addLabels / addComment / closeIssue → all **403** (fresh this loop); workflow-file push → **REJECTED**                | Documented §7                                                                                  |

**Skills used**: `github-workflow-automation` (loaded this loop — permission model informed the capability probes; pnpm workflow patterns (`pnpm/action-setup`, `cache: 'pnpm'`, `pnpm-lock.yaml` hashFiles) used as the acceptance template for the `iterate.yml` fix).

**Subagents used**: none. All work was sequential live-GitHub verification (label recompute, cluster confirmation, acceptance re-checks, suite run). Parallel explore/librarian agents cannot share this session's `gh` auth state and would duplicate the fresh probes the contract requires each loop.

---

## 3. Action Log

| Timestamp (UTC) | Action                                          | Target                                                        | Result                                                                  |
| --------------- | ----------------------------------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 18:50           | `gh repo view` — detect default branch          | repo                                                          | `main` confirmed                                                        |
| 18:50           | `gh pr list --state open`                       | repo                                                          | **0 open PRs**                                                          |
| 18:50           | `gh issue list --state open`                    | repo                                                          | **82 open issues**                                                      |
| 18:51           | Fresh probe: `gh issue edit 789 --add-label P3` | issue 789                                                     | **403** `addLabelsToLabelable`                                          |
| 18:52           | Fresh probe: `gh issue close 496 --comment …`   | issue 496                                                     | **403** `addComment`                                                    |
| 18:52           | Fresh probe: `gh issue comment 496`             | issue 496                                                     | **403** `addComment`                                                    |
| 18:53           | Fresh probe: `gh issue close 496` (no comment)  | issue 496                                                     | **403** `closeIssue`                                                    |
| 18:53           | `gh auth status` / `gh api user`                | token                                                         | `github-actions[bot]` GITHUB_TOKEN; `gh api user` → **403**             |
| 18:53           | `git fetch` + `git push --dry-run`              | origin/main                                                   | both **OK** (git transport allowed)                                     |
| 18:54           | Step 1 label script (82 issues)                 | open issues                                                   | 33 compliant / 49 plan rows (§4) — **identical to 2026-12-09/10 plans** |
| 18:55           | Step 2/3 cluster re-confirmation                | open issues                                                   | 10 clusters, all members open (§5)                                      |
| 18:55           | Step 4 — verify P0 #496                         | `distributed-rate-limiter.ts`, `trpc.ts`, env, compose        | **6/6 shipped** (§6.2)                                                  |
| 18:56           | Verify P1 peers fresh                           | CSRF, RBAC, k8s/auth tests, e2e, env, webhook redaction, RBAC | all **shipped** (§6.3)                                                  |
| 18:56           | `git checkout -b ci/pnpm-iterate-2026-12-11`    | from `origin/main` @ `271a139`                                | created                                                                 |
| 18:56           | `git am` 2026-12-10 patch                       | fix commit                                                    | applied clean → `69a8d1c` (+14/−4 on `iterate.yml`)                     |
| 18:57           | `pnpm install --frozen-lockfile`                | workspace                                                     | OK (7.4s)                                                               |
| 18:57           | `pnpm qa:ci-validate`                           | workflows                                                     | ✅ All workflow files are valid                                         |
| 18:57           | grep npm residue in workflows                   | `.github/workflows/*.yml`                                     | **NO** `npm ci`/`package-lock`/`~/.npm` matches                         |
| 18:58           | `pnpm typecheck`                                | workspace                                                     | **EXIT 0** (turbo 9/9)                                                  |
| 18:58           | `pnpm lint`                                     | workspace                                                     | **EXIT 0** (turbo 9/9)                                                  |
| 18:59           | `pnpm test`                                     | workspace                                                     | **160 files / 2241 tests passed**, EXIT 0                               |
| 19:00           | `pnpm build`                                    | workspace                                                     | **EXIT 0**                                                              |
| 19:01           | Push probe (workflow-file change)               | `ci/pnpm-iterate-2026-12-11`                                  | **REJECTED** — verbatim in §7                                           |
| 19:02           | Create audit branch from synced `origin/main`   | `docs/issue-manager-audit-2026-12-11`                         | created @ `271a139`                                                     |
| 19:05           | Write audit doc                                 | `docs/issue-manager-audit-2026-12-11.md`                      | this file                                                               |

---

## 4. Step 1 — Issue Normalization (READ-ONLY: writes are 403)

Contract: exactly one category (`bug|enhancement|feature|docs|refactor|chore|test|ci|security`) and exactly one priority (`P0|P1|P2|P3`).

**Fresh result: 33/82 compliant. 49 issues need label changes — all blocked by 403.** Set-level output is identical to the 2026-12-09 loop2 and 2026-12-10 plans (recomputed this loop from live `gh issue list`, not copied).

### 4.1 Missing priority (38 issues)

`305, 584, 595, 628, 630, 631, 632, 634, 635, 636, 668, 697, 713, 719, 720, 721, 722, 723, 724, 725, 726, 727, 728, 729, 731, 744, 748, 749, 751, 752, 753, 754, 755, 785, 786, 787, 788, 789`

### 4.2 Missing category (12 issues)

`595, 635, 670, 697, 744, 748, 749, 751, 752, 753, 754, 755`

### 4.3 Multi-category violations — reduce to exactly one (13 issues)

`305, 496, 498, 515, 522, 523, 549, 550, 551, 581, 584, 688, 713`

### 4.4 Full 49-row plan (pending write access)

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

| Cluster                  | Issues                            | Canonical | Plan                                                                                                                        |
| ------------------------ | --------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------- |
| pnpm-in-CI               | **305, 584, 595, 670, 744**       | #305      | Close 584/595/670/744 → #305. **Fix now re-applied on `ci/pnpm-iterate-2026-12-11` — push-blocked, patch preserved (§6.4)** |
| Distributed rate limiter | **496 (P0), 480 (P1)**            | #496      | Close #480 → #496; both shipped (§6.2).                                                                                     |
| .nvmrc                   | **720, 748**                      | #748      | Close #720 → #748; both shipped (`.nvmrc` = `22.14.0`).                                                                     |
| Testing umbrella         | **581** ⊃ 549, 550, 551, 500, 501 | #581      | Close children → #581 after verifying each child shipped (all shipped §6.3).                                                |
| E2E Playwright           | **628, 501, 724**                 | #501      | Close 628/724 → #501; `tests/e2e/` has 11 specs + `fixtures.ts`.                                                            |
| Auth/RBAC security       | **498, 721**                      | #498      | Close #721 → #498; `authorization.ts` + `rbac.test.ts` shipped.                                                             |
| Barrel exports           | **687, 523, 667**                 | #667      | Close 687/523 → #667; `docs/export-boundaries.md` exists.                                                                   |
| API docs generation      | **731, 749, 503**                 | #731      | Close 749/503 → #731; `openapi.ts` + `docs-generator.ts` exist.                                                             |
| Bundle size              | **708, 729**                      | #729      | Close #708 → #729; `size-limit` configured in `apps/nextjs` (`size:check` script verified).                                 |
| Observability            | **486, 580**                      | #486      | Keep both open (OTel shipped in instrumentation; Sentry partial).                                                           |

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
| 4   | Graceful degradation when Redis unavailable | `IS_REDIS_CONFIGURED` + `InMemoryRateLimiter` fallback (L17, L50, L158–191 "using in-memory fallback")      |
| 5   | Unit tests for rate limiter                 | `distributed-rate-limiter.test.ts`, `distributed-rate-limiter-sync.test.ts`, `rate-limiter.test.ts` — green |
| 6   | Documentation for setup/configuration       | `.env.example` Redis block; `docker-compose.yml` Redis service (L31, L56, L93–95)                           |

**No code change required for #496.** Full suite re-run on the fix branch this loop: typecheck 0, lint 0, **2241/2241 tests passed**, build 0.

### 6.3 High-priority peers — shipped (fresh spot-checks this loop)

| Issue                        | Status  | Evidence this loop                                                                        |
| ---------------------------- | ------- | ----------------------------------------------------------------------------------------- |
| #498 P1 RBAC                 | SHIPPED | `packages/api/src/authorization.ts`, `rbac.test.ts`                                       |
| #515 P1 CSRF                 | SHIPPED | `csrfProtection` occurrences in `packages/api/src/trpc.ts`                                |
| #480 P1 rate limiter         | SHIPPED | duplicate of #496 — same distributed module                                               |
| #549/#500 P1 auth tests      | SHIPPED | `packages/auth/clerk.test.ts` present; vitest `include` covers `apps/nextjs/src/**`       |
| #550 P1 coverage             | SHIPPED | `vitest.config.ts` L16 `include: packages/**, apps/nextjs/src/**`                         |
| #551 P1 k8s tests            | SHIPPED | `packages/api/src/router/k8s.test.ts`, `k8s-router.test.ts`                               |
| #581 P1 test umbrella        | SHIPPED | children shipped (incl. `packages/api/src/router/{customer,stripe}*.test.ts`)             |
| #501/#628/#724 e2e           | SHIPPED | 11 specs + `fixtures.ts` under `tests/e2e/`                                               |
| #786 security secret log     | SHIPPED | `apps/nextjs/src/app/api/webhooks/stripe/route.ts` L163: safeSerializeError will redact   |
| #722 security env validation | SHIPPED | `initEnvValidation()` called in `apps/nextjs/src/instrumentation.ts` L20                  |
| #632 security logging audit  | SHIPPED | `packages/api/src/sensitive-data-logging.test.ts`                                         |
| #785 bug dup next            | SHIPPED | `packages/stripe/package.json` — 0 `next` entries in deps/devDeps (verified by count)     |
| #789 peerDeps                | SHIPPED | `packages/ui` `peerDependencies` = `{next, react, react-dom}`; no react in `dependencies` |
| #719/#720/#748               | SHIPPED | root `tsconfig.json`, `.nvmrc`=`22.14.0` (fresh `cat .nvmrc` this loop)                   |

### 6.4 Residual genuine defect: pnpm-in-CI cluster — RE-APPLIED, PUSH-BLOCKED

Cluster **#305/#584/#595/#670/#744**. `.github/workflows/iterate.yml` was the only workflow still using npm (fresh grep this loop found residue only in `iterate.yml`: L58–59 cache path/key, L72 & L342 `npm ci || true`).

**Changes on branch `ci/pnpm-iterate-2026-12-11` (commit `69a8d1c`, +14/−4, `git am` of the authoritative 2026-12-10 patch applied clean against `main` @ `271a139`):**

1. Architect job L72 & Fixer job L342: `npm ci || true` → `pnpm install --frozen-lockfile || true`
2. Cache path `~/.npm` → `~/.pnpm-store`
3. Cache key `hashFiles('**/package-lock.json')` → `hashFiles('pnpm-lock.yaml')`
4. Added `pnpm/action-setup@v6` (`run_install: false`) before `setup-node` in both jobs
5. Added `cache: 'pnpm'` to both `setup-node` steps

**Verification (all green this loop):**

- `pnpm qa:ci-validate` → ✅ All workflow files are valid
- `grep -n "npm ci\|package-lock\|~/.npm" .github/workflows/*.yml` → no matches
- Full suite: typecheck 0 / lint 0 / **2241 tests passed** / build 0

**Push result: REJECTED** — verbatim in §7. Branch retained locally; **patch preserved and verified**:

```bash
git apply --check docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch   # exit 0 on main @ 271a139
git am docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch              # apply + commit (done this loop → 69a8d1c)
```

> The older `docs/patches/fix-pnpm-consistency-iterate-744.patch` **no longer applies** to current `main` (context drift). The 2026-12-10 patch is authoritative.

---

## 7. Capability Matrix (fresh probes, this loop)

| Capability                                               | Result                                                                                                                                 |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `gh issue edit --add-label`                              | **403** `Resource not accessible by integration (addLabelsToLabelable)`                                                                |
| `gh issue comment`                                       | **403** `addComment`                                                                                                                   |
| `gh issue close --comment`                               | **403** `addComment`                                                                                                                   |
| `gh issue close` (no comment)                            | **403** `closeIssue`                                                                                                                   |
| `gh api user` (auth identity)                            | **403** (integration token — expected)                                                                                                 |
| `gh auth status`                                         | `github-actions[bot]` GITHUB_TOKEN active                                                                                              |
| `git fetch` / `git push --dry-run`                       | **ALLOWED**                                                                                                                            |
| Workflow-file git push (`.github/workflows/iterate.yml`) | **REJECTED**: `refusing to allow a GitHub App to create or update workflow .github/workflows/iterate.yml without workflows permission` |
| `gh pr create`                                           | exercised by this audit PR (see PR)                                                                                                    |
| Token                                                    | `github-actions[bot]` GITHUB_TOKEN                                                                                                     |

---

## 8. Final state

**blocked (with reason)**

| Item                             | State                                                                                                                      |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Audit branch                     | `docs/issue-manager-audit-2026-12-11` from `origin/main` @ `271a139` (this PR)                                             |
| Fix branch                       | `ci/pnpm-iterate-2026-12-11` @ `69a8d1c` — **cannot be pushed** (workflows permission); patch preserved in `docs/patches/` |
| Open PRs                         | 0 before this PR                                                                                                           |
| Open issues                      | **82** (unchanged — issue API writes 403)                                                                                  |
| Issue **#496** (P0, 6/6 shipped) | **still OPEN** — close/comment/label all 403                                                                               |
| pnpm-in-CI cluster (#305 et al.) | **fix re-applied + suite green, push-blocked**                                                                             |
| Suite health (fix branch)        | typecheck ✅ lint ✅ 2241/2241 tests ✅ build ✅                                                                           |

Blockers requiring human/GitHub App permission changes:

1. **`issues: write`** — Steps 1–3 label/close plans, #496 closure, and Phase 1–3 issue creation cannot execute until granted.
2. **`workflows` scope** — iterate.yml pnpm fix cannot push until granted (patch ready: `docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch`; branch `ci/pnpm-iterate-2026-12-11` @ `69a8d1c`).

Note: `Closes #N` in a PR body did **not** auto-close issues when merged via `gh pr merge --admin` with this App token (confirmed 2026-12-09). Prefer an explicit close once `issues: write` exists.

FAIL-SAFE check: the contract asks to create an issue when an action's safety is uncertain — issue creation itself returns **403** (`createIssue`, confirmed on prior loops), so the uncertainty/blocker is documented here instead of guessed around.

---

## 9. Actionable next steps for a privileged operator

1. Grant App `issues: write` → run the 49-row label plan (§4.4), then close duplicate clusters (§5), then close all shipped issues in §6.2/§6.3 with evidence comments (starting with P0 #496).
2. Grant App `workflows` → push branch `ci/pnpm-iterate-2026-12-11` (or `git am docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch`) and merge; closes #305/#584/#595/#670/#744.
3. Superseded artifact: delete or archive `docs/patches/fix-pnpm-consistency-iterate-744.patch` once the fresh patch lands (it no longer applies to `main`).
