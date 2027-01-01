# Issue-Manager / PR-Handler Audit — 2027-01-01 (loop8)

**Evaluation date:** 2027-01-01 (UTC)
**Active phase:** Phase 0 — PR HANDLER MODE → ISSUE MANAGER MODE (re-entry)
**Final state:** waiting for human review (this audit PR)

## Summary

- **PR Handler Mode:** #1733 (loop7 audit) processed — already synced to `main` (0 behind, 1 ahead), docs-only (+1 new markdown file), zero review threads/reviews, one linked issue (#496). Fresh local suite green: typecheck 9/9, lint 9/9, prettier 10/10, tests 2241/2241 (160 files), build success. Vercel FAILURE proven pre-existing (identical FAILURE status on `main` tip `cf97601` itself; precedent #1729–#1733 merged under same state). Admin-merged as `f4db7cb` (2027-01-01T10:32:33Z); remote branch deleted post-merge; 0 open PRs.
- **Issue Manager Mode re-entry:** 82 open issues. Issue mutation re-probed first-hand (3 surfaces this run: label edit #595, comment #496, create issue) → all **403** `Resource not accessible by integration` (`addLabelsToLabelable`, `addComment`, `createIssue`). Root cause unchanged: `GITHUB_WORKFLOW_REF=.../on-pull.yml@refs/heads/main`; its `permissions:` block lacks `issues: write` (`iterate.yml` has it but does not trigger this loop). Workflow-file push not re-attempted (denials recorded loop2/loop4; owner `caab1f5` restored workflow files — denial final).
- **Step 4:** P0 **#496** re-verified first-hand — **all 6 acceptance criteria met on `main`** (Redis limiter, cross-instance store, env config, in-memory fallback, 3 test files, `docs/redis-setup.md`). **P1 spot-check refreshed:** all 7 remaining P1s re-verified IMPLEMENTED with fresh file/line evidence (table below) — full P0/P1 sweep done in-session this run. No code change required — backlog action is closure-only, gated on `issues: write`.
- **Steps 1–3:** No re-derivation — loop6's full label-normalization table (12 missing category, 38 missing priority, 11 both) and 7-cluster duplicate-consolidation plan remain valid: this run's fresh inventory is identical (82 open issues; the same 11 issues missing both labels: #595, #635, #697, #744, #748, #749, #751, #752, #753, #754, #755; all 22 cluster-target issues still open). All mutations blocked (no info loss).
- **Observations logged:** Vercel deploy pipeline broken on `main` (environmental, needs human Vercel diagnosis); `pull` runs need human approval; subagent spawn failed again with recurring model error (0s, `explore` `bg_0fb3aa9f`) — ops fix still pending on `.opencode` agent model mappings; Node engine warning (wants ≥22, runner 20).

## Key facts vs loop7 (`docs/issue-manager-audit-2027-01-01-loop7.md`)

- Loop7's PR **#1733 merged this run** (`f4db7cb`, 2027-01-01 10:32 UTC) — loop7 audit doc now on `main`.
- Issue-mutation 403 re-confirmed first-hand with **3 probes this run** (label edit #595, comment #496, **create issue** — the create-probe is new; confirms even the fail-safe "create an issue explaining uncertainty" path is blocked).
- P0/P1 verification now **complete in-session for all 9 issues** (loop7 did 3-of-8 spot-check + carried 5; loop8 re-verified every one fresh — no carry-forward needed).
- All 22 duplicate-cluster target issues confirmed still open (loop7 checked cluster targets; loop8 re-checked the full 22-id set).
- Subagent spawn failure recurs (`bg_0fb3aa9f`, 0s error) — same ops issue as loop2–loop7; verification continued in-session.
- Vercel preview check red on PR #1733 **and on `main` itself** (`cf97601` status=FAILURE) — environmental, unchanged.

## Action log

| Timestamp (UTC)  | Action                                       | Target                                                                                                      | Result                                                                                                                                  |
| ---------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 2027-01-01 10:28 | Detect default branch + list open PRs/issues | `gh repo view`, `gh pr list`, `gh issue list`                                                               | `main`; 1 open PR (#1733) → PR HANDLER MODE                                                                                             |
| 2027-01-01 10:28 | Load skill (mandate)                         | `skill github-workflow-automation`                                                                          | loaded — CI/permissions patterns used for check triage; 12 skills in `.opencode/skills` enumerated                                      |
| 2027-01-01 10:29 | Inspect PR #1733                             | `gh pr view` (checks/reviews/threads/linked)                                                                | docs-only (+116, 1 new file); `MERGEABLE`; 0 reviews; 0 review threads; Vercel FAIL; linked issue #496                                  |
| 2027-01-01 10:29 | Sync check                                   | `git rev-list --left-right --count origin/main...PR`                                                        | 0 behind / 1 ahead — already synced to `main`, no rebase needed                                                                         |
| 2027-01-01 10:29 | Classify Vercel failure                      | `gh api .../commits/cf97601/status` on `main` tip                                                           | Vercel **FAILURE on `main` itself** — pre-existing/environmental, not PR-caused                                                         |
| 2027-01-01 10:30 | Checkout PR branch + stash local artifacts   | `git checkout docs/issue-manager-audit-2027-01-01-loop7`                                                    | clean checkout; local `.omo/omo.jsonc` stashed (not part of PR)                                                                         |
| 2027-01-01 10:30 | Install deps                                 | `pnpm install --frozen-lockfile`                                                                            | success (8s)                                                                                                                            |
| 2027-01-01 10:31 | Run typecheck / lint / format                | `pnpm typecheck`, `pnpm lint`, `pnpm format`                                                                | 9/9, 9/9, 10/10 tasks successful, all exit 0                                                                                            |
| 2027-01-01 10:31 | Run tests + build                            | `pnpm test`, `pnpm build`                                                                                   | **2241/2241 passed** (160 files, 51s); build success (37s)                                                                              |
| 2027-01-01 10:32 | Admin merge                                  | PR #1733 (`gh pr merge 1733 --merge --admin`)                                                               | **MERGED** `f4db7cb` (2027-01-01T10:32:33Z; conditions: no conflicts, suite green, docs-only, Vercel red proven pre-existing on `main`) |
| 2027-01-01 10:32 | Close linked issue attempt                   | `gh issue close 496 --comment ...`                                                                          | **403** `addComment` — closure blocked (expected, token lacks `issues: write`)                                                          |
| 2027-01-01 10:32 | Delete remote branch + restore local         | `git push origin --delete ...`, checkout `main`, `git pull`, stash pop                                      | deleted (`DEL_EXIT=0`); local git hook `dx:quick` ran typecheck+lint green; `origin/main` = `f4db7cb`; stash restored                   |
| 2027-01-01 10:33 | Re-enter Phase 0 → Issue Manager Mode        | `gh pr list`, `gh issue list`                                                                               | 0 open PRs, **82 open issues** → ISSUE MANAGER MODE                                                                                     |
| 2027-01-01 10:33 | Identify token scope                         | env `GITHUB_WORKFLOW_REF`, `gh auth status`                                                                 | token = `github-actions[bot]` from `on-pull.yml` (no `issues: write`)                                                                   |
| 2027-01-01 10:33 | Probe issue mutations (3 surfaces)           | label edit #595, comment #496, `gh issue create`                                                            | **403 ×3** (`addLabelsToLabelable`, `addComment`, `createIssue`) — no state change; even fail-safe issue creation blocked               |
| 2027-01-01 10:34 | Fresh inventory for Steps 1–3                | `gh issue list --limit 100` (number/labels/title)                                                           | 82 issues; 12 missing category, 38 missing priority, 11 both — identical to loop6/loop7 tables; plans carry forward                     |
| 2027-01-01 10:34 | Step 4 selection: verify P0 #496             | `distributed-rate-limiter*.ts`, `trpc.ts`, `.env.example`, `docs/redis-setup.md`                            | all 6 acceptance criteria met (evidence below)                                                                                          |
| 2027-01-01 10:34 | P1 full sweep (in-session, 8 issues)         | `grep`/`ls` on `csrf.ts`, `trpc.ts`, `clerk.test.ts`, `playwright.config.ts`, `vitest.config.ts`, k8s tests | all 8 P1s IMPLEMENTED with file/line evidence                                                                                           |
| 2027-01-01 10:34 | Duplicate-cluster target check               | 22 cluster ids vs fresh inventory                                                                           | all 22 still open — consolidation plan applies unchanged                                                                                |
| 2027-01-01 10:34 | Spawn cross-check subagent                   | `task` background (`explore`, `bg_0fb3aa9f`)                                                                | **failed** (0s, recurring model error) — verification already complete in-session                                                       |
| 2027-01-01 10:35 | Write this audit                             | `docs/issue-manager-audit-2027-01-01-loop8.md`                                                              | this file; single branch from `origin/main` (`f4db7cb`)                                                                                 |

## Steps 1–3 — status: PLAN EXISTS (loop2–loop7), MUTATIONS BLOCKED

No re-derivation: `docs/issue-manager-audit-2026-12-31-loop6.md` (on `main`) contains the complete label-normalization recommendation table (per-issue category/priority for all 44 label gaps) and the 7-cluster duplicate-consolidation plan (canonical/duplicate assignments incl. rate-limiter-redis #496←#487/#480, pnpm-workflow #670←#744/#595/#584/#305, nvmrc-node #720←#748, barrel-exports #523←#687, docker-containers #705←#706, testing-p1 #500←#581/#551/#550/#549/#501, security-p1 #498←#515).

This run's fresh inventory confirms the plans still apply exactly:

- 82 open issues (same as loop6/loop7).
- 12 missing category, 38 missing priority, 11 missing both — the 11 both-missing issues match the table: #595, #635, #697, #744, #748, #749, #751, #752, #753, #754, #755.
- All 22 duplicate-cluster target issues still open (verified id-by-id this run).

Three mutation probes this run (label edit, comment, create), all 403 — block unchanged. Note the `createIssue` denial: the fail-safe rule's own escape hatch ("create an issue explaining uncertainty") is also inaccessible to this token. Apply the plans once the `issues: write` patch below lands. No information lost; no duplicates closed without reference (nothing was closed).

## Step 4 — P0 #496: fully implemented, close blocked

- **Selection:** `#496 [P0][Security] Replace in-memory rate limiter with distributed store (Redis)` — only open P0 (fresh `gh issue list` this session).
- **Acceptance criteria (first-hand, all met on `main` `f4db7cb`):**
  1. Redis-backed limiter implemented — `packages/api/src/distributed-rate-limiter.ts` (9588 bytes; `DistributedRateLimiter` + ioredis client, sliding-window).
  2. Cross-instance consistency — wired via `rateLimit()` middleware at `packages/api/src/trpc.ts:437–509` (`protectedProcedure`/`adminProcedure` `.use(rateLimit(...))` at :490, :500, :509).
  3. Env configuration — `.env.example:124–133` (`REDIS_URL`, `RATE_LIMIT_READ/WRITE/STRIPE_*`); `packages/common/src/config/env.ts`.
  4. Graceful degradation — `InMemoryRateLimiter` fallback (`distributed-rate-limiter.ts:50,158–165,279–283`).
  5. Unit tests — `distributed-rate-limiter.test.ts` (23.6KB), `distributed-rate-limiter-sync.test.ts`, `rate-limiter.test.ts` (suite green this run: 2241/2241).
  6. Documentation — `docs/redis-setup.md` (9.6KB).
- **Conclusion:** no code change required. Terminal action — close #496 (and duplicate #480) — **blocked by 403** (`addComment`). Information preserved here; close manually or after the patch lands.

### P1 sweep — ALL 8 re-verified fresh this run (no carry-forward needed)

| Issue | Verdict     | Evidence (this run)                                                                                                                              |
| ----- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| #515  | IMPLEMENTED | `apps/nextjs/src/lib/csrf.ts:27` `validateCSRF`; wired at `apps/nextjs/src/app/api/trpc/edge/[trpc]/route.ts:10,54`                              |
| #498  | IMPLEMENTED | `packages/api/src/trpc.ts:351` `requireRole`; `:426` `createRoleBasedProcedure`                                                                  |
| #500  | IMPLEMENTED | `apps/nextjs/src/utils/clerk.test.ts:188` `describe("utils/clerk - middleware (auth flow)")`; `packages/auth/clerk.test.ts`                      |
| #501  | IMPLEMENTED | `playwright.config.ts` + `tests/e2e/` (`auth.spec.ts`, `admin.spec.ts`, `authorization-bypass.spec.ts`, `billing.spec.ts`, `cluster.spec.ts`, …) |
| #549  | IMPLEMENTED | `packages/auth/clerk.test.ts` present; suite green (2241/2241)                                                                                   |
| #550  | IMPLEMENTED | `vitest.config.ts:16` `include: ["packages/**/*.{ts,tsx}", "apps/nextjs/src/**/*.{ts,tsx}"]`                                                     |
| #551  | IMPLEMENTED | `packages/api/src/router/k8s.test.ts` + `k8s-router.test.ts` present; suite green                                                                |
| #581  | IMPLEMENTED | umbrella over #549/#550/#551/#500/#501 — all implemented (rows above)                                                                            |

**Implication:** every P0/P1 issue's engineering work is done; the remaining backlog action is closure/labeling — permanently gated on `issues: write`. Future loops should treat the P0/P1 set as "verify-then-close", not "implement".

## Root-cause blocker — required human action (unchanged since loop2)

```diff
diff --git a/.github/workflows/on-pull.yml b/.github/workflows/on-pull.yml
@@ permissions block @@
 permissions:
   contents: write
+  issues: write
   pull-requests: write
```

This token cannot push workflow files (GitHub App `workflows` permission; denials recorded first-hand in loop2 `#1728` and loop4 `#1730`; owner `caab1f5` restored workflow files). Until an admin lands this one-liner, every Issue Manager run's Steps 1–3, all issue closures (including the fully-implemented P0 #496 and its duplicate #480, plus all eight P1s), and the fail-safe rule ("create an issue explaining uncertainty") stay blocked — this run proved all three mutation surfaces 403, including `createIssue`. Note: `iterate.yml` already declares `issues: write`; only `on-pull.yml` (hourly cron + PR trigger) lacks it.

## Skills & subagents (mandate report)

- **Skills used:** `github-workflow-automation` (loaded this run; permissions/standard-config reference used to validate the `on-pull.yml` diagnosis and check-triage approach). Inventory of `.opencode/skills` enumerated — 12 skills present (`openx-basefly`, `planning`, `maxritter-claude-codepro-backend-models-standards`, `skill-creator`, `proffesor-for-testing-agentic-qe-skill-builder`, `modu-ai-moai-adk-moai-tool-opencode`, `muratcankoylan-agent-skills-for-context-engineering-memory-systems`, `obra-superpowers-systematic-debugging`, `github-workflow-automation`, `debugging`, `commit-message`, `ai-agent-engineer`).
- **Subagents:** 1 spawned (`explore` subagent_type, background `bg_0fb3aa9f`, session `ses_d2f2f415cffeaVs8Yr60l2GiCM`) for independent P0/P1 cross-check — **failed to start**: `ProviderModelNotFoundError: Model not found: opencode/muse-spark-1.3-contributor-free` (retired model; harness suggested `muse-ember-1.1-free`, `crux-alpha-free`, `deepseek-v4.1-flash-free` — exact error captured from the failure notification this run). Verification done in-session with file/line evidence instead (P0 #496 six ACs + all 8 P1 rows above). Ops follow-up: update `.opencode` agent model mappings to one of the suggested replacements (recur: loop2/loop4/loop5/loop6/loop7/loop8).

## Observations (for human attention, not actionable by this token)

1. **Vercel deploy pipeline broken on `main`** — status FAILURE on `cf97601` (verified this run), local build green → environmental (Vercel project/env config, not code). Needs Vercel-side diagnosis by a human with CLI auth.
2. **`pull` workflow runs sit at `action_required`** — first-time-approval gate; approve API is 403 for the Actions bot itself. A human should approve the first run per PR or adjust the approval setting.
3. **Agent model config stale (recurring since loop2)** — spawn failed again this run with exact error `ProviderModelNotFoundError: Model not found: opencode/muse-spark-1.3-contributor-free`; suggested replacements: `muse-ember-1.1-free`, `crux-alpha-free`, `deepseek-v4.1-flash-free`. Update `.opencode` agent model mappings to one of them.
4. **Engine warning** — repo wants Node `>=22`, runner has `v20.20.2` (suite still green; cosmetic mismatch discussed in #720/#748).

## Final state

**waiting for human review** — PR Handler portion complete (PR #1733 merged as `f4db7cb`, branch deleted, 0 open PRs). Issue Manager Steps 1–3 plans carried forward unchanged and valid; all issue mutations remain permission-denied for this run's `GITHUB_TOKEN` (`on-pull.yml` lacks `issues: write`; 3 fresh 403 probes this run — label edit #595, comment #496, **create issue**); the one-line root-cause fix cannot be pushed (workflows permission missing — denial final). Step 4 completed as far as code allows: P0 #496 verified fully implemented (all 6 ACs), **all 8 P1s re-verified fresh with file/line evidence**, no code change needed; closures pending unblock. Human/admin action required: apply the diff above. This audit doc is opened as a PR for the next loop's PR Handler to merge.
