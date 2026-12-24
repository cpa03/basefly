# Issue Manager Audit — 2026-12-24

**Active phase**: ISSUE MANAGER MODE (Phase 0 entry decision: 0 open PRs → 82 open issues → ISSUE MANAGER MODE; Phases 1–3 not entered)
**Decision summary**: No open PRs, so PR Handler Mode skipped. 82 open issues found → Issue Manager Mode executed Steps 1–4. Every GitHub **issue mutation is 403-blocked** in this run (root cause: the `pull` workflow / `on-pull.yml` grants `pull-requests: write` + `contents: write` but **no `issues: write`** — that grant exists only in `iterate.yml`). Steps 1–3 therefore produce executable plans (below) instead of mutations; Step 4 completed first-hand verification of the P0 and hit the same 403 at the administrative close → FAIL-SAFE.
**Run context**: workflow `pull`, event `schedule`, job `ci`, token `github-actions[bot]`, DEFAULT_BRANCH = `main` (`4d4789a`).

---

## 0. Permission boundary (root cause, re-confirmed this run)

| Probe             | Command                                                    | Result                                        |
| ----------------- | ---------------------------------------------------------- | --------------------------------------------- |
| Label edit        | `gh issue edit 786 --add-label security`                   | ❌ 403 `addLabelsToLabelable`                 |
| Issue comment     | `gh issue comment 786 --body …`                            | ❌ 403 `addComment`                           |
| Issue create      | `gh api -X POST repos/…/issues`                            | ❌ 403                                        |
| Issue close       | `gh issue close 496 --reason completed`                    | ❌ 403 `addComment`                           |
| Issue close (dup) | `gh issue close 480 --reason duplicate --duplicate-of 496` | ❌ 403 `closeIssue`                           |
| Repo permissions  | `gh api repos/cpa03/basefly --jq .permissions`             | `admin/maintain/pull/push/triage` all `false` |
| Git push          | `git push --dry-run origin HEAD:refs/heads/…`              | ✅ works (`contents: write` on this workflow) |

**Why**: this run is the `pull` workflow. `.github/workflows/on-pull.yml` declares `permissions: contents: write, pull-requests: write, actions: read, repository-projects: write, id-token: write` — no `issues: write`. `iterate.yml` does declare `issues: write`, but it only runs on push-to-main / 4-hour cron / dispatch, and its embedded prompt is not this contract.

**Remediation (requires human / a run with `issues: write`)**: add `issues: write` to `on-pull.yml` permissions. Note: workflow-file pushes by `GITHUB_TOKEN` are rejected (`caab1f5 chore: restore workflow files to remote state (no workflows write permission)`), so this cannot be self-served from this run.

---

## 1. STEP 1 — Normalization plan (49 issues; mutations blocked)

82 open issues audited; 43 fully conformant; **49 need normalization**. Full plan (execute when `issues: write` available):

### 1a. Missing both category and priority (10)

| #   | Add category | Add priority | Notes                                                 |
| --- | ------------ | ------------ | ----------------------------------------------------- |
| 755 | enhancement  | P2           | composite index — first-hand verified shipped (§4.3)  |
| 754 | test         | P2           | Stripe webhook idempotency tests                      |
| 753 | enhancement  | P2           | route-based code splitting                            |
| 752 | enhancement  | P3           | CLI output utilities                                  |
| 751 | enhancement  | P2           | tRPC bundle size                                      |
| 749 | enhancement  | P3           | AI API testing/doc generator (innovation, not `test`) |
| 748 | enhancement  | P3           | .nvmrc — first-hand verified shipped (§4.3)           |
| 744 | ci           | P3           | pnpm in iterate.yml (dup of #305)                     |
| 697 | docs         | P3           | corrupted doc formatting (docs, not `bug`)            |
| 595 | ci           | P3           | workflows use npm (dup of #305)                       |

### 1b. Missing category only (1)

| #   | Add category | Notes                                                    |
| --- | ------------ | -------------------------------------------------------- |
| 670 | ci           | has P3; "Fix iterate.yml to use pnpm" → `ci` (not `bug`) |

### 1c. Missing priority (28)

| #   | Add    | #   | Add    | #   | Add |
| --- | ------ | --- | ------ | --- | --- |
| 789 | P3     | 726 | P3     | 668 | P3  |
| 788 | P2     | 725 | P2     | 636 | P3  |
| 787 | P2     | 724 | P2     | 635 | P3  |
| 786 | **P1** | 723 | P2     | 634 | P2  |
| 785 | P2     | 722 | **P1** | 632 | P2  |
| 731 | P3     | 721 | **P1** | 631 | P2  |
| 729 | P2     | 720 | P3     | 630 | P3  |
| 728 | P2     | 719 | P3     | 628 | P2  |
| 727 | P3     | 713 | P2     | 584 | P3  |
|     |        |     |        | 305 | P3  |

Also: **#635** carries non-contract label `documentation` → add contract category `docs`.

### 1d. Multi-category violations (exactly-one-category rule; 11)

Keep primary (bold), remove secondary:

| #                       | Keep         | Remove                |
| ----------------------- | ------------ | --------------------- |
| 496                     | **security** | enhancement           |
| 515                     | **security** | enhancement           |
| 498                     | **security** | enhancement           |
| 688                     | **security** | enhancement           |
| 581, 551, 550, 549, 713 | **test**     | enhancement           |
| 584, 305                | **ci**       | enhancement           |
| 523                     | **refactor** | enhancement           |
| 522                     | **ci**       | enhancement, refactor |

---

## 2. STEP 2 — Duplicate detection plan (closures blocked)

| Cluster                | Canonical     | Close as duplicate     | First-hand status this run                                                                           |
| ---------------------- | ------------- | ---------------------- | ---------------------------------------------------------------------------------------------------- |
| Redis rate limiter     | **#496** (P0) | #480                   | SHIPPED — 98/98 tests + 6/6 ACs (§4)                                                                 |
| pnpm in CI workflows   | **#305**      | #584, #595, #670, #744 | NOT shipped — `iterate.yml:72,342` still `npm ci \|\| true`; workflow-blocked (no `workflows` write) |
| .nvmrc pinning         | **#720**      | #748                   | SHIPPED — `.nvmrc` = `22.14.0` (valid)                                                               |
| Playwright E2E         | **#501**      | #628, #724             | SHIPPED — `playwright.config.ts` + 12 specs in `tests/e2e/`                                          |
| API router tests       | **#551**      | #631, #725             | SHIPPED — `router/*.test.ts` suites present (integration, stripe, customer, k8s, admin, hello)       |
| Sensitive-data logging | **#632**      | #786                   | #786 SHIPPED — webhook route has no `slice(-8)` secret logging                                       |
| AI API docs generation | **#731**      | #749 (related)         | not re-verified                                                                                      |
| Admin authorization    | **#498**      | #721 (related)         | not re-verified                                                                                      |

No information loss: every duplicate's unique title/body text must be appended into the canonical issue before closing.

## 3. STEP 3 — Consolidation plan (blocked)

| Group                                | Issues                       | Proposed single issue                                                                                                                                                                              |
| ------------------------------------ | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Workflow package-manager consistency | #305, #584, #595, #670, #744 | One tracked issue: "iterate.yml still runs `npm ci` (lines 72, 342); migrate to pnpm" — canonical #305, body absorbs the rest. **Blocked**: `.github/workflows/*` pushes rejected by token policy. |
| Node version pinning                 | #720, #748                   | Already resolved → close both completed (dedup to #720)                                                                                                                                            |
| E2E coverage                         | #501, #628, #724             | Already resolved → close all completed (dedup to #501)                                                                                                                                             |
| API router test coverage             | #551, #631, #725, #754       | Dedup to #551; keep #754 (Stripe idempotency) open as the only distinct remainder                                                                                                                  |

---

## 4. STEP 4 — Repair mode: P0 #496

**Selection**: P0 exists → `[P0][Security] Replace in-memory rate limiter with distributed store (Redis)` (#496). No code change needed; verification executed first-hand.

### 4.1 Acceptance criteria (6/6 ✅, evidence this run)

| #   | Criterion                   | Evidence (first-hand)                                                                                                                                                       |
| --- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Redis-backed rate limiter   | `packages/api/src/distributed-rate-limiter.ts` — `DistributedRateLimiter` ZSET sliding window (`zremrangebyscore`/`zcard`/`zadd`/`expire` pipeline, L208–215)               |
| 2   | Consistent across instances | `trpc.ts:443` `await limiter.checkAsync(identifier)`; shared `RATE_LIMIT_PREFIX` keys                                                                                       |
| 3   | Env configuration           | `.env.example:124` `REDIS_URL`; `:128–133` 6× `RATE_LIMIT_*`; `packages/common/src/config/env.ts:57,62`                                                                     |
| 4   | Graceful degradation        | `InMemoryRateLimiter` fallback + `logger.warn` on Redis failure (`distributed-rate-limiter.ts:96,188,241`); edge runtime short-circuit (`:169`)                             |
| 5   | Unit tests                  | **98/98 passed this run** — `vitest run` on `rate-limiter.test.ts` + `distributed-rate-limiter.test.ts` + `distributed-rate-limiter-sync.test.ts` (3 files, 1.27s, v4.1.11) |
| 6   | Setup documentation         | `docs/redis-setup.md` (explicitly references #496, OWASP A01:2021); `docs/blueprint.md:706–712`                                                                             |

### 4.2 Repair action → BLOCKED

Administrative close of #496 (and duplicate #480) attempted → **403 on `addComment` / `closeIssue`** → FAIL-SAFE: no guessing, documented here. Both remain open pending a run with `issues: write`.

### 4.3 Other first-hand spot-checks (this run)

| Issue        | Finding                                                                                  |
| ------------ | ---------------------------------------------------------------------------------------- |
| #786         | ✅ fixed — no `STRIPE_WEBHOOK_SECRET.slice(-8)` logging in webhook route                 |
| #785         | ✅ fixed — no duplicate `next` dependency in `packages/stripe/package.json`              |
| #755         | ✅ shipped — `@@index([authUserId, plan, stripeCurrentPeriodEnd])` at `schema.prisma:44` |
| #720/#748    | ✅ shipped — `.nvmrc` = `22.14.0`                                                        |
| #305 cluster | ❌ open — `iterate.yml` still `npm ci \|\| true` (L72, L342); workflow-push blocked      |

---

## 5. Action log

| Timestamp (UTC)  | Action                                   | Target                                                          | Result                                                         |
| ---------------- | ---------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- |
| 2026-12-24T11:06 | Phase 0.1: open PR query                 | repo                                                            | 0 open PRs → continue                                          |
| 2026-12-24T11:06 | Phase 0.2: open issues query             | repo                                                            | 82 open issues → ISSUE MANAGER MODE                            |
| 2026-12-24T11:07 | Inventory + label audit                  | 82 issues                                                       | 43 conformant / 49 need normalization                          |
| 2026-12-24T11:08 | Write-permission probes                  | #786 label/comment/create                                       | all 403 — `issues: write` absent from `on-pull.yml`            |
| 2026-12-24T11:09 | Root-cause: workflow permissions         | `on-pull.yml` vs `iterate.yml`                                  | confirmed; remediation requires human (workflow push rejected) |
| 2026-12-24T11:10 | Step 4 selection                         | P0 #496                                                         | selected (only P0 on board)                                    |
| 2026-12-24T11:12 | `pnpm install --frozen-lockfile`         | repo                                                            | ✅ exit 0 (7s)                                                 |
| 2026-12-24T11:14 | Step 4 verification: rate-limiter suites | 3 test files                                                    | ✅ **98/98 passed** (1.27s)                                    |
| 2026-12-24T11:14 | AC evidence sweep                        | `.env.example`, `env.ts`, `docs/redis-setup.md`, fallback paths | 6/6 ✅                                                         |
| 2026-12-24T11:15 | Close #496 / #480, label #789            | gh issue mutations                                              | ❌ 403 ×3 → FAIL-SAFE                                          |
| 2026-12-24T11:16 | Duplicate/shipped evidence sweep         | .nvmrc, playwright, stripe pkg, schema, workflows               | results in §2/§4.3                                             |
| 2026-12-24T11:17 | Step 1 label plan generated              | 49 issues                                                       | table in §1 (execution blocked)                                |
| 2026-12-24T11:18 | Audit doc committed, PR created          | `docs/issue-manager-audit-2026-12-24.md`                        | see PR (this document)                                         |

## 6. Skills & subagents used

- **Skill `github-workflow-automation`** (loaded): workflow permission model, `agent-workspace`/git-operation references → informed root-cause of the 403s and safe PR strategy.
- **Skill `ulw-loop`**: not found in registry (command unavailable); contract executed from the inline prompt.
- **Subagents**: none spawned this run (all exploration done directly with grep/glob/read; no `task()` invocations). Prior-loop precedent: `explore` spawns failed with `ProviderModelNotFoundError`.

## 7. Final state

**waiting for human review** (PR with this audit) **+ blocked** on issue writes (Steps 1–3 plans and the #496/#480 closures cannot execute until `issues: write` is granted to the `pull` workflow or a human applies the §1–§3 tables).

Unblock checklist for a human:

1. Add `issues: write` to `.github/workflows/on-pull.yml` `permissions:` (or run the `iterate.yml` architect job with this contract).
2. Apply §1 label plan (49 issues).
3. Close duplicates per §2 with cross-references; consolidate §3 groups.
4. Close #496 (completed) and #480 (duplicate-of #496) — code verified shipped, 98/98 green.
5. Optional: grant `workflows` write so the pnpm migration of `iterate.yml` (#305 cluster) can land.
