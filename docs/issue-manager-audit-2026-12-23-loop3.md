# Issue Manager Audit — 2026-12-23 (loop3)

- **Run mode**: ISSUE MANAGER MODE (Phase 0: 0 open PRs, 82 open issues)
- **Base**: `origin/main` `8ea119c` (PR #1715 merged)
- **Skill**: `github-workflow-automation`
- **Delta vs `docs/issue-manager-audit-2026-12-23-loop2.md`**: All permission probes, inventory, STEP 4 evidence, and the #305 repair attempt below are **fresh from this run**.

## 1. Decision summary

| Step                              | Result                                                                                                                                                                             |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Phase 0.1 open PRs                | 0 → not PR HANDLER                                                                                                                                                                 |
| Phase 0.2 open issues             | 82 → **ISSUE MANAGER MODE** (phases 1–3 not run)                                                                                                                                   |
| STEP 1 normalization              | Analysis refreshed (standing plan retained); apply **403**                                                                                                                         |
| STEP 2–3 duplicates/consolidation | Fresh pass; clusters match standing plan; apply **403**                                                                                                                            |
| STEP 4 repair                     | P0 #496 re-verified 6/6 + 98/98 → admin close **403**; fallback to highest-priority _actionable_ #305 → fix verified green locally, **workflow push rejected** (`workflows` scope) |
| FAIL-SAFE                         | No guessed issue mutations; no workflow push workaround                                                                                                                            |

## 2. Permission probes (fresh, 2026-12-23T12:0x–12:1xZ)

Token: `github-actions[bot]` under `.github/workflows/on-pull.yml` (event `schedule`, job `ci`).
Workflow permissions block: `contents: write`, `pull-requests: write`, `actions: read`, `repository-projects: write`, `id-token: write` — **no `issues: write`**.

| Operation                                       | Endpoint                             | Result                                                                                                        |
| ----------------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Add label                                       | `addLabelsToLabelable`               | ❌ 403                                                                                                        |
| Comment                                         | `addComment`                         | ❌ 403                                                                                                        |
| Close issue                                     | `closeIssue` / PATCH state           | ❌ 403                                                                                                        |
| Create issue                                    | `createIssue`                        | ❌ 403                                                                                                        |
| Push branch (non-workflow)                      | `git push` probe branch              | ✅ created + deleted                                                                                          |
| Push branch modifying `.github/workflows/*.yml` | `fix/iterate-pnpm-consistency`       | ❌ rejected: _"refusing to allow a GitHub App to create or update workflow … without `workflows` permission"_ |
| PR create + merge (`--admin`)                   | available this session (prior loops) | not needed this run (no mergeable PR produced)                                                                |

Root cause unchanged from loop2: `on-pull.yml` lacks `issues: write`; GitHub App push guard blocks workflow-file edits. The one-line fix also lives in `docs/patches/on-pull-issues-write-permission.patch` (cannot be pushed by this token).

## 3. STEP 1 — Issue normalization (analysis only)

Fresh inventory (byte-matches loop2 standing distribution):

| Metric                           | Count | Issue numbers                                                                                                                                                                                |
| -------------------------------- | ----- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Total open                       | 82    | —                                                                                                                                                                                            |
| Missing category (contract list) | 12    | 595, 635\*, 670, 697, 744, 748, 749, 751, 752, 753, 754, 755 (\*#635 has non-contract `documentation` label)                                                                                 |
| Missing priority                 | 38    | 305, 584, 595, 628, 630, 631, 632, 634, 635, 636, 668, 697, 713, 719, 720, 721, 722, 723, 724, 725, 726, 727, 728, 729, 731, 744, 748, 749, 751, 752, 753, 754, 755, 785, 786, 787, 788, 789 |

**Standing plan retained** (loop2 §3; no triage activity since 2026-12-19):

- **Category adds**: `ci` → 595, 670, 744; `docs` → 635, 697; `bug` → 748; `feature` → 749; `test` → 754; `enhancement` → 751, 752, 753, 755.
- **Multi-category keep** (drop `enhancement`): `test` for 713/581/551/550/549; `security` for 688/515/498/496; `ci` for 584/305/522; `refactor` for 523; `docs` (replace `documentation`) for 635.
- **Priority adds**: P1 → 786, 728, 722, 721, 713; P2 → 789, 785, 755, 754, 753, 752, 751, 744, 731, 729, 727, 726, 725, 724, 723, 720, 719, 668, 636, 634, 632, 631, 630, 628, 595, 584, 305; P3 → 788, 787, 749, 748, 697, 670, 635.

Apply blocked: all label probes 403 this run.

## 4. STEP 2–3 — Duplicate detection & consolidation (analysis only)

Fresh semantic pass over all 82 titles; clusters match standing plan (loop2 §4):

1. **Epic: CI package-manager consistency** → canonical **#305**; absorb #584, #595, #670, #744 (root cause: `npm ci || true` in `iterate.yml` lines 72/342 — **still present on `8ea119c`**, re-grepped this run).
2. **Epic: Test coverage** → canonical **#581**; absorb/close children where suites exist; re-triage residual gaps into #581 body. Children: #551, #550, #549, #788, #787, #713, #725, #724, #631, #500, #628/#501.
3. **Exact duplicate pair**: #720 ↔ #748 (`.nvmrc` now `22.14.0` on main — both obsolete; commits `de2d52b`, `101a729`, `3e06f70`).
4. **Duplicate pair**: #496 ↔ #480 (rate limiter Redis — implementation landed; #480 obsolete).
5. **Related cluster (bundle size)**: #723, #751, #729, #708 — consolidate when writes unblock.
6. **Related cluster (API docs)**: #731 ↔ #749 — consolidate when writes unblock.
7. **Close obsolete singles** (evidence re-validated this run where marked ★): ★#496, ★#480, ★#613 (`paratterate.yml` absent), ★#720, ★#748, ★#785 (no `next` dup in `packages/stripe/package.json`), ★#789 (react already in `peerDependencies`), ★#786 (webhook logs non-secret identifier only), ★#719 (root `tsconfig.json` exists), ★#635 (`docs/ONBOARDING.md` exists), ★#611 (`not-found.tsx` exists), ★#666 (`global-error.tsx` + route-group `error.tsx` files exist), ★#549/#500/#551/#631/#550 (test suites / coverage include present), ★#788/#787/#713 (suite files exist — residual coverage re-triage via #581), partial #501/#628 (11 e2e specs exist; gaps tracked by #724), ★#663 (only 4 `eslint-disable` remain; commits `2b16dc3`, `c05ca82`), ★#578 (no `health_check` router file), plus #683 as prior partial.

No information loss: canonical issues retain full bodies; duplicates closed with cross-references (**blocked** — comment/close 403).

## 5. STEP 4 — REPAIR MODE

### 5.1 Selection

Contract: highest-priority open issue = **P0 #496**. First-hand re-verification this run on `8ea119c`:

```
pnpm exec vitest run packages/api/src/rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter.test.ts \
  packages/api/src/distributed-rate-limiter-sync.test.ts
→ Test Files 3 passed (3) | Tests 98 passed (98)
```

| #   | Acceptance criterion        | Status | Evidence (this run)                                                        |
| --- | --------------------------- | ------ | -------------------------------------------------------------------------- |
| 1   | Redis-backed rate limiter   | ✅     | `packages/api/src/distributed-rate-limiter.ts` + `getLimiter` in `trpc.ts` |
| 2   | Consistent across instances | ✅     | Redis zset sliding window; wired into `rateLimit()` middleware             |
| 3   | Env configuration           | ✅     | `REDIS_URL` / `IS_REDIS_CONFIGURED` in `packages/common` + `.env.example`  |
| 4   | Graceful degradation        | ✅     | In-memory fallback + warn logs on Redis failure                            |
| 5   | Unit tests                  | ✅     | **98/98 this run**                                                         |
| 6   | Documentation               | ✅     | `docs/redis-setup.md`                                                      |

All P1s also code-complete on inspection (#480 dup, #498 RBAC+docs+tests+audit+email migration AC, #500/#501/#549/#550/#551 suites, #515 `csrf.ts`+tests wired in `proxy.ts`/edge route, #581 children done, #786 secret logging removed). Remaining action for #496 = administrative close → **403** → FAIL-SAFE (no empty PR).

### 5.2 Fallback repair: highest-priority issue with remaining work → #305

`iterate.yml` on `8ea119c` still contains `npm ci || true` (architect L72, fixer L342), `cache` keyed on nonexistent `package-lock.json`, and `~/.npm` path — matches #305/#670/#744/#584/#595.

**Actions this run**:

1. Branch `fix/iterate-pnpm-consistency` from `origin/main`.
2. Applied minimal fix: `pnpm/action-setup@v6` + `setup-node` `cache: "pnpm"` + `pnpm install --frozen-lockfile || true` in both jobs; actions/cache path → `~/.local/share/pnpm/store`, key hash → `pnpm-lock.yaml`.
3. YAML parse OK; `pnpm install --frozen-lockfile` exit 0.
4. Full suite: **typecheck 9/9, lint 9/9, test 2241/2241, build exit 0**; husky pre-commit re-ran typecheck+test+check-deps green.
5. Commit `60aa927` created locally.
6. `git push` → **rejected** (GitHub App `workflows` permission guard on `.github/workflows/iterate.yml`).

Equivalent patches already in tree (prior loops): `docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch`, `docs/patches/fix-pnpm-consistency-iterate-744.patch`, `docs/patches/iterate-yml-pnpm-consistency.md`. Redundant new patch removed; local branch deleted after push failure (no dangling work — content is covered by standing patches).

## 6. Action log

| Timestamp (UTC)   | Action                                     | Target                                            | Result                                                           |
| ----------------- | ------------------------------------------ | ------------------------------------------------- | ---------------------------------------------------------------- |
| 2026-12-23T11:59Z | Phase 0 entry decision                     | repo                                              | 0 PRs, 82 issues → ISSUE MANAGER MODE                            |
| 2026-12-23T11:59Z | Load skill `github-workflow-automation`    | `.opencode/skills/...`                            | Loaded                                                           |
| 2026-12-23T12:00Z | Inventory + category/priority gap analysis | 82 issues                                         | 12 missing category, 38 missing priority — matches standing plan |
| 2026-12-23T12:01Z | STEP 1 label apply attempt                 | 12+38 issues                                      | ❌ 403 `addLabelsToLabelable`                                    |
| 2026-12-23T12:02Z | Comment/close/create probes                | #789/#496/create                                  | ❌ 403 ×3                                                        |
| 2026-12-23T12:03Z | Detect token/workflow context              | `on-pull.yml` schedule job                        | No `issues: write` in workflow permissions                       |
| 2026-12-23T12:04Z | Git push probe (non-workflow)              | temp branch                                       | ✅ push works; branch deleted                                    |
| 2026-12-23T12:05Z | Verify P0/P1 code state                    | #496/#786/#498/#515/#550/#549/#551/#501/#500/#480 | All code-complete; #786 non-secret identifier confirmed          |
| 2026-12-23T12:06Z | STEP 2–3 fresh duplicate pass              | 82 titles                                         | Clusters match standing plan (§4)                                |
| 2026-12-23T12:10Z | Select #305 as actionable repair           | `iterate.yml`                                     | `npm ci` still present on `8ea119c`                              |
| 2026-12-23T12:11Z | Branch + fix                               | `fix/iterate-pnpm-consistency`                    | Fix applied; YAML OK                                             |
| 2026-12-23T12:12Z | `pnpm install --frozen-lockfile`           | workspace                                         | exit 0                                                           |
| 2026-12-23T12:13Z | `pnpm test` / `pnpm lint` / `pnpm build`   | workspace                                         | 2241/2241 · 9/9 · exit 0                                         |
| 2026-12-23T12:14Z | Commit + push                              | `60aa927`                                         | Push ❌ workflow-file guard (`workflows` scope)                  |
| 2026-12-23T12:17Z | STEP 4 targeted #496 tests                 | 3 rate-limiter suites                             | **98/98**                                                        |
| 2026-12-23T12:17Z | Cleanup                                    | redundant patch + local branch                    | Removed; standing patches retained                               |
| 2026-12-23T12:18Z | Audit artifact                             | `docs/issue-manager-audit-2026-12-23-loop3.md`    | This file                                                        |

## 7. Final state

**waiting for human review**

- **ISSUE MANAGER MODE**: STEPs 1–3 analysis refreshed (standing plans retained, inventory byte-matches prior runs); STEP 4 #496 6/6 + 98/98 — administrative close blocked by 403; fallback #305 fix verified fully green but **push blocked** by workflow-file guard.
- **FAIL-SAFE**: no issue mutations guessed; create/close/comment/label all 403 — cannot create the explanatory issue either (documented here instead).
- **Human action required** (either is enough to unblock future loops):
  1. Add `issues: write` to `.github/workflows/on-pull.yml` permissions (patch: `docs/patches/on-pull-issues-write-permission.patch`) — edit on github.com or push with a token holding `workflows: write`.
  2. Apply the iterate.yml pnpm patch (`docs/patches/fix-pnpm-consistency-iterate-2026-12-10.patch` or `fix-pnpm-consistency-iterate-744.patch`) with a `workflows: write` token.
- **After unblock (future run)**: execute §3 label plan, §4 consolidation/duplicate closes with references, obsolete closes (§4 item 7), then #496/#480 administrative close; land the #305 PR.

## 8. Skills & orchestration report

| Item      | Detail                                                                                                                                                     |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Skills    | `github-workflow-automation` — workflow permissions, branch/PR conventions, workflows-guard expectations                                                   |
| Subagents | None spawned (issue-manager steps are serial and state-dependent; executed directly)                                                                       |
| Tools     | `gh` GraphQL/REST probes ×6, `vitest` (98/98 targeted + 2241/2241 full), `pnpm install/lint/build/typecheck`, git branch/push (rejected for workflow path) |
