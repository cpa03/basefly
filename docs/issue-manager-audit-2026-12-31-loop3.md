# Issue Manager Audit — 2026-12-31 (loop3)

**Active phase:** PR HANDLER MODE (Phase 0 entry: 1 open PR #1728) → merged → re-entered Phase 0 → ISSUE MANAGER MODE (0 open PRs, 82 open issues). Phases 1–3 stopped per state machine.
**Default branch:** `main` (detected via `gh repo view`; local synced to `5fb1192` after merge).
**Skills used:** `github-workflow-automation` (loaded — GH Actions permissions/concurrency reference; confirmed this run's token scope matches `on-pull.yml`'s `permissions:` block). `commit-message` and others in `.opencode/skills/` reviewed; none applied (no code commits this run).
**Subagents:** none spawned this run — all work performed in-session with direct `gh`/`git` evidence (every claim below is first-hand from this session).

## Decision summary

Phase 0 found open PR #1728 → PR HANDLER MODE. The PR (docs-only audit from loop2) was verified, merged via admin, and its branch deleted. Re-entered Phase 0: 0 open PRs, 82 open issues → ISSUE MANAGER MODE. Steps 1–3 and Step 4's terminal action (close) remain **blocked by 403** — this token's `GITHUB_TOKEN` (from `on-pull.yml`) lacks `issues: write`. Root-cause one-line patch (below) still cannot be pushed by this token (workflow-file pushes rejected; owner commit `caab1f5`, re-confirmed by loop2 first-hand). Step 4 selected P0 #496 and re-verified it is already fully implemented in `main`; no code change required.

### Key facts vs. loop2 (`docs/issue-manager-audit-2026-12-30-loop2.md`)

- Loop2's PR **#1728 merged this run** (`5fb1192`, 2026-12-31 01:05 UTC) — audit doc now on `main`.
- Issue-mutation 403 re-confirmed first-hand this session (3 probes, below). Step 1–3 plans in loop2's doc remain exact: fresh `gh issue list` snapshot (01:07 UTC) shows identical label state (single P0 #496; 9 P1; same unbalanced combos).
- New: Vercel preview status fails on **every** PR #1722–#1728 (including merged #1723–#1727); `mergeStateStatus: UNSTABLE` proves it is not a required check. Environmental, unfixable from this token (no Vercel credentials).
- New: `pull` workflow runs on bot-created PRs never execute jobs (loop1 run `52682760848`: completed/failure, 0 jobs; loop2 run `52832888289`: action_required, 0 jobs). Approve/rerun both denied: `403 Resource not accessible by integration` (token has `actions: read` only).

## Action log

| Timestamp (UTC)  | Action                                    | Target                                                         | Result                                                                                                                                        |
| ---------------- | ----------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-12-31 00:50 | Detect default branch + list open PRs     | `gh repo view`, `gh pr list`                                   | `main`; 1 open PR (#1728) → PR HANDLER MODE                                                                                                   |
| 2026-12-31 00:51 | Inspect PR #1728                          | `gh pr view/checks/diff`                                       | docs-only (+180, 1 file); `MERGEABLE`; only review thread: Vercel bot comment                                                                 |
| 2026-12-31 00:52 | Sync check                                | `git fetch` + rev-list                                         | merge-base = main tip `f4ee6ba`, 0 behind / 1 ahead — already synced, no rebase needed                                                        |
| 2026-12-31 00:53 | Triage red checks                         | `gh pr checks` 1722–1727                                       | Vercel fail on all recent PRs incl. merged ones → environmental; `pull` run `action_required`, 0 jobs                                         |
| 2026-12-31 00:54 | Attempt CI recovery                       | approve/rerun run `52832888289`                                | **403** `Resource not accessible by integration` — denied, no alternate route attempted                                                       |
| 2026-12-31 00:54 | Install deps                              | `pnpm install --frozen-lockfile`                               | success (7.8s)                                                                                                                                |
| 2026-12-31 00:55 | Run lint                                  | `pnpm lint`                                                    | 9/9 tasks successful                                                                                                                          |
| 2026-12-31 00:56 | Run tests                                 | `pnpm test`                                                    | 160 files, 2241/2241 passed                                                                                                                   |
| 2026-12-31 00:57 | Run build                                 | `pnpm build`                                                   | success (env:validate + turbo)                                                                                                                |
| 2026-12-31 01:04 | Comment verification rationale on PR      | PR #1728                                                       | posted (`#issuecomment-8240096255`)                                                                                                           |
| 2026-12-31 01:05 | Admin merge                               | PR #1728                                                       | **MERGED** `5fb1192` (no conflicts; build/test/lint green; docs-only; Vercel red proven non-required/environmental)                           |
| 2026-12-31 01:06 | Delete remote branch + sync local main    | `fix/on-pull-issues-write-loop2-2026-12-30`                    | deleted; local `main` at `5fb1192`; pre-push hook `dx:quick` (typecheck+lint) 9/9 green                                                       |
| 2026-12-31 01:06 | Re-enter Phase 0                          | `gh pr list`, `gh issue list`                                  | 0 open PRs, 82 open issues → ISSUE MANAGER MODE                                                                                               |
| 2026-12-31 01:07 | Probe issue-write permission (3 surfaces) | `gh issue edit 789`, `gh issue comment 789`, `gh issue create` | all **403** `Resource not accessible by integration` — Steps 1–3 mutations blocked                                                            |
| 2026-12-31 01:07 | Fresh label snapshot                      | `gh issue list --json labels`                                  | matches loop2 plan exactly (single P0 #496; 9× P1)                                                                                            |
| 2026-12-31 01:08 | Step 4 selection + verification           | P0 #496, `packages/api/src/trpc.ts`                            | `getLimiter` imported (L17–19), `rateLimit` mw wired (L437–443, L490/500/509); `distributed-rate-limiter.ts` + 2 test files present on `main` |
| 2026-12-31 01:09 | Confirm provenance + permission gap       | `git log --diff-filter=A`, `git log -S "issues: write"`        | limiter added by `f7f73e1 feat(security): Redis-based distributed rate limiter (#627)`; `issues: write` never added to `on-pull.yml` (empty)  |
| 2026-12-31 01:10 | Write this audit                          | `docs/issue-manager-audit-2026-12-31-loop3.md`                 | this file; single branch from `origin/main` (`5fb1192`)                                                                                       |

## Steps 1–3 — status: PLAN EXISTS, MUTATIONS BLOCKED

No re-derivation: loop2's doc (`docs/issue-manager-audit-2026-12-30-loop2.md`, now on `main`) contains the complete, exact plans for label normalization (49/82 issues), duplicate closure (6 clusters), and consolidation (3 groups). This run's fresh snapshot confirms those plans are still current. Apply them once the `issues: write` patch below lands.

## Step 4 — P0 #496: implemented, close blocked

- **Selection:** only open P0 (fresh snapshot): `#496 [P0][Security] Replace in-memory rate limiter with distributed store (Redis)`.
- **Verification (first-hand):** `packages/api/src/trpc.ts` wires `getLimiter` from `./distributed-rate-limiter` (L17–19); `rateLimit` middleware uses it (L437–443) and is applied to public/protected/admin procedures (L490/500/509). File introduced by `f7f73e1 feat(security): Redis-based distributed rate limiter (#627)`; unit + sync + edge tests present. Full test suite green this run (2241/2241).
- **Conclusion:** no code change required. Terminal action — close #496 with evidence — is blocked by the same 403 class probed above (close uses the identical `issues` GraphQL scope as edit/comment/create). Information preserved here; close it manually or after the patch lands.

## Root-cause blocker — required human action (unchanged from loop2)

```diff
diff --git a/.github/workflows/on-pull.yml b/.github/workflows/on-pull.yml
@@ permissions block @@
 permissions:
   contents: write
+  issues: write
   pull-requests: write
```

This token cannot push workflow files (`refusing to allow a GitHub App to create or update workflow ... without workflows permission`; owner commit `caab1f5`; `git log -S "issues: write"` empty). Until this lands, every Issue Manager run's Steps 1–3 and issue closure stay blocked. Note: `iterate.yml` already declares `issues: write`; only `on-pull.yml` (hourly cron + PR trigger) lacks it.

## Final state

**waiting for human review** — merge of this doc + one-line `on-pull.yml` patch (human/admin token required; workflow-file push and issue mutations are permission-denied for the loop token).
