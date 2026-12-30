# Issue Manager Audit — 2026-12-30

**Active phase:** ISSUE MANAGER MODE (Phase 0 entry: 0 open PRs → open issues present)
**Default branch:** `main`
**Skills used:** `github-workflow-automation` (gh/CI patterns), `openx-basefly` (project conventions)
**Subagents:** none (direct orchestration; analysis performed in-session)

## Decision summary

Phase 0 found no open pull requests and 82 open issues, so the state machine entered ISSUE MANAGER MODE and stopped Phases 1–3. Steps 1–3 ran as read-only analysis because the current workflow token (`on-pull.yml`) lacks `issues: write` (GraphQL/REST issue mutations return 403). Step 4 selected P0 #496 and verified it is already fully implemented. This document preserves all analysis so no information is lost; the accompanying workflow change adds `issues: write` so subsequent runs can apply labels, close duplicates, and comment.

## Action log

| Timestamp (UTC)  | Action                           | Target                                        | Result                                                                         |
| ---------------- | -------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------ |
| 2026-12-30 04:40 | Detect default branch            | origin/HEAD                                   | `main`                                                                         |
| 2026-12-30 04:40 | List open PRs                    | gh pr list                                    | 0 open PRs → no PR Handler Mode                                                |
| 2026-12-30 04:40 | List open issues                 | gh issue list                                 | 82 open issues → Issue Manager Mode                                            |
| 2026-12-30 04:41 | Load skill                       | github-workflow-automation                    | Loaded; informed gh/CI approach                                                |
| 2026-12-30 04:42 | Compute label normalization plan | 82 issues                                     | 49 issues need category/priority label changes                                 |
| 2026-12-30 04:43 | Apply labels                     | 49 issues                                     | **BLOCKED** — `Resource not accessible by integration` (no `issues: write`)    |
| 2026-12-30 04:44 | Probe token capabilities         | gh api / git                                  | Read OK; label create OK; issue label/comment/create/close DENIED; git push OK |
| 2026-12-30 04:45 | Root-cause permission gap        | .github/workflows/on-pull.yml                 | Missing `issues: write` (present in iterate.yml)                               |
| 2026-12-30 04:46 | Duplicate/consolidation analysis | 82 issues                                     | Clusters identified (see Step 2/3)                                             |
| 2026-12-30 04:47 | Select repair target             | P0 #496                                       | Highest-priority issue selected                                                |
| 2026-12-30 04:48 | Verify #496 implementation       | packages/api, docs, tests                     | Fully implemented; all acceptance criteria met                                 |
| 2026-12-30 04:49 | Run test suite                   | pnpm test                                     | **160 files / 2241 tests passed**                                              |
| 2026-12-30 04:50 | Open fix branch                  | fix/on-pull-issues-write-and-audit-2026-12-30 | Branch created from origin/main                                                |

---

## Step 1 — Issue normalization (PLANNED — apply after `issues: write` lands)

Canonical category set: `bug | enhancement | feature | docs | refactor | chore | test | ci | security`
Canonical priority set: `P0 | P1 | P2 | P3`

49 of 82 issues require label changes. Full machine-readable plan: regenerate with the same heuristic script against `gh issue list --state open --json number,title,body,labels`.

### Summary of planned changes

**Missing priority only (add P0–P3):** #789 P2, #788 P1, #787 P2, #786 P1, #785 P3, #731 P3, #729 P2, #728 P1, #727 P3, #726 P2, #725 P2, #724 P1, #723 P3, #722 P1, #721 P1, #720 P3, #719 P3, #668 P3, #636 P2, #634 P2, #632 P1, #631 P2, #630 P2, #628 P2, #305 P2

**Missing category + priority:** #755 enhancement/P2, #754 test/P2, #753 enhancement/P2, #752 chore/P2, #751 enhancement/P2, #749 feature/P2, #748 chore/P1, #744 ci/P2, #697 docs/P1, #670 chore/(has P3), #635 docs/P2, #595 ci/P2

**Category conflicts (keep specific, drop `enhancement`):**

- #713 → test (drop enhancement), add P2
- #688 → security (drop enhancement)
- #584 → ci (drop enhancement), add P2
- #581, #551, #550, #549 → test (drop enhancement)
- #523 → refactor (drop enhancement)
- #522 → ci (drop enhancement + refactor)
- #515, #498, #496 → security (drop enhancement)
- #305 → ci (drop enhancement), add P2

**Priority conflicts:** none detected beyond single-label issues.

---

## Step 2 — Duplicate detection (CLOSE after permissions allow)

### Confirmed duplicates (close secondary → canonical)

| Canonical (keep)                                 | Duplicate (close)      | Rationale                                                                                                                                                                                             |
| ------------------------------------------------ | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **#496** (P0, implemented)                       | **#480** (P1)          | Same work: replace in-memory rate limiter with Redis. #496 is higher priority and fully shipped (`distributed-rate-limiter.ts`, docs/redis-setup.md). Close #480 with reference to #496.              |
| **#305** (earliest pnpm standardization)         | #584, #595, #670, #744 | All: GitHub Actions should use pnpm not npm / iterate.yml pnpm consistency. Keep #305 as umbrella; close others as duplicates (preserve any unique file lists in closing comment).                    |
| **#501** (P1 Playwright E2E critical journeys)   | #628                   | Both: implement Playwright E2E tests. #501 has higher priority label.                                                                                                                                 |
| **#748** (invalid .nvmrc value — file exists)    | #720                   | #720 claims .nvmrc missing; file exists with value `20`. #748 is the accurate remaining defect. Close #720 as outdated/duplicate.                                                                     |
| **#631** (API router tests k8s/customer/stripe)  | #725                   | Both: add integration tests for API routers. Keep #631 (more specific router list).                                                                                                                   |
| **#523** (audit/optimize barrel exports)         | #687                   | Both concern barrel exports/index.ts. Keep #523 (includes tree-shaking audit scope).                                                                                                                  |
| **#581** (P1 consolidate testing infrastructure) | #550, #549, #551       | #581 explicitly consolidates testing infra work; the others are individual test-coverage items that fit under it. Close as grouped duplicates **only after** folding their bodies into #581 (Step 3). |

### Near-duplicates (review before closing)

| Pair                 | Note                                                                                                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| #723 vs #751 vs #753 | Bundle size / code splitting — related but different layers (client components vs tRPC router vs dashboard routes). Keep separate or consolidate under a new epic only if desired. |
| #613 vs pnpm cluster | #613 is “remove duplicate workflow file” — different defect; keep separate.                                                                                                        |
| #515 vs #688         | CSRF middleware vs general middleware.ts — overlapping; #515 is the security-scoped one.                                                                                           |

---

## Step 3 — Consolidation of small issues (group → one meaningful issue)

### Group A — Testing infrastructure umbrella → under #581 (P1)

Fold in as sub-tasks / linked children (bodies already exist; do not lose text):

- #550 include apps/nextjs in coverage config
- #549 tests for packages/auth (0% coverage)
- #551 tests for k8s router
- #631 / #725 API router integration tests (after dedupe)
- #713 packages/common unit tests
- #787 packages/db migration/schema tests
- #788 critical UI component tests
- #754 Stripe webhook idempotency tests
- #628 / #501 / #724 Playwright E2E (after dedupe)
- #729 bundle size regression tests

**Action:** Update #581 body with checklist of child issues; close children as “tracked in #581” (or leave open with parent link — prefer closing only true duplicates, use checklist for tracking).

### Group B — CI pnpm consistency → under #305

Fold: #584, #595, #670, #744. Keep #613 (duplicate workflow file) and #726 (dependency consistency) separate — different failure modes.

### Group C — Node version pinning → under #748

Fold: #720 (stale “missing .nvmrc” claim).

---

## Step 4 — Repair mode: P0 #496

**Selection:** Only P0 in the backlog → #496 _[P0][Security] Replace in-memory rate limiter with distributed store (Redis)_.

### Acceptance criteria verification

| Criterion                                   | Status | Evidence                                                                                                                                                        |
| ------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Redis-backed rate limiter implemented       | ✅     | `packages/api/src/distributed-rate-limiter.ts` — `DistributedRateLimiter` (ZSET sliding window via ioredis)                                                     |
| Rate limits consistent across instances     | ✅     | Shared Redis keys with `RATE_LIMIT_PREFIX`; used by `getLimiter()` in tRPC `rateLimit` middleware (`packages/api/src/trpc.ts`)                                  |
| Configuration via environment variables     | ✅     | `REDIS_URL`, `RATE_LIMIT_*` in `.env.example` (lines 118–133); `packages/common/src/config/env.ts` exports `REDIS_URL`, `IS_REDIS_CONFIGURED`                   |
| Graceful degradation when Redis unavailable | ✅     | `InMemoryRateLimiter` fallback on connect failure and per-check Redis errors; edge runtime falls back (`IS_EDGE`)                                               |
| Unit tests for rate limiter                 | ✅     | `rate-limiter.test.ts`, `distributed-rate-limiter.test.ts`, `distributed-rate-limiter-sync.test.ts` — full suite **160 files / 2241 tests passed** (2026-12-30) |
| Documentation for setup/configuration       | ✅     | `docs/redis-setup.md` (194 lines, references #496); linked from `docs/README.md`                                                                                |

**Result:** No code changes required for #496. Implementation shipped in `f7f73e1 feat(security): Redis-based distributed rate limiter (#627)` with follow-up fixes.

**Close action (blocked this run):** Close #496 as completed; close #480 as duplicate of #496.

---

## Permission gap (root cause of blocked mutations)

`.github/workflows/on-pull.yml` declared:

```yaml
permissions:
  contents: write
  pull-requests: write
  # missing: issues: write
  actions: read
  repository-projects: write
  id-token: write
```

`iterate.yml` already has `issues: write`. Without it, Issue Manager Mode cannot label, comment, or close issues. **This PR adds `issues: write` to `on-pull.yml`.**

## Final state

- **Current run:** waiting for human review (PR opened with workflow fix + this audit).
- **Blocked for this run:** applying Step 1 labels; executing Step 2/3 closes (403 on issue mutations).
- **Unblocked for next run:** Steps 1–4 executable once `issues: write` merges.

## Fail-safe note

Uncertainty about acting without `issues: write` was resolved by probing capabilities (read OK, write denied) rather than guessing; analysis retained here per fail-safe rule (issue creation itself was also denied, so this document is the durable record).
