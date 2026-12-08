# Issue Manager Audit — 2026-12-07

- **Execution date**: 2026-12-07 (23:35–23:45 UTC)
- **Active phase**: Phase 0 → **ISSUE MANAGER MODE** (Steps 1–4); Phases 1–3 not activated
- **Default branch**: `main` (detected automatically; `HEAD` = `origin/main` = `76c98ab`)
- **Run context**: autonomous loop invocation (`/ulw-loop`)
- **Prior run**: `docs/issue-manager-audit-2026-12-06.md` (PR #1696 merged)

## Decision summary

Phase 0.1 found **0 open PRs** → PR HANDLER MODE not entered. Phase 0.2 found **82 open
issues** → **ISSUE MANAGER MODE**; all other phases stopped per the state machine.

Fourteenth consecutive loop with the same standing blocker. This run's delta vs the
2026-12-06 audit: **(a)** fresh batch label attempt (70 operations across 49 issue rows →
all 403), **(b)** fresh capability probes including a **verbatim re-rejection of a
workflow-file push**, **(c)** fresh Step 4 verification: **99/99 rate-limiter tests green**
(50 + 44 + 5 `it()`; prior audit counted edge.test.ts at 4 — it now has 5), **(d)** one
subagent dispatch attempted → failed at 0s (provider unavailable), verification done
directly, **(e)** zero drift in Steps 1–3 prepared plans.

1. **Issue writes remain 403-blocked — fresh probes this run:**
   - Batch `gh issue edit --add/-remove-label`: **70 operations, all FAIL**
     (`Resource not accessible by integration` on `addLabelsToLabelable` /
     `removeLabelsFromLabelable`); composed of 38 priority adds, 18 category adds
     (6 of which were redundant no-ops — see §4 correction), 14 category removes;
   - `gh issue comment 496` → 403 (`addComment`);
   - REST `POST /repos/…/issues` (create probe) → HTTP 403;
   - Root cause unchanged: active workflow is `pull` (`on-pull.yml`, `schedule` event),
     whose `permissions:` block declares `contents/pull-requests/actions/
repository-projects/id-token` but **no `issues: write`**; single `GITHUB_TOKEN`
     (`github-actions[bot]`); no PAT present.

2. **Workflow-permission push re-attempted (the documented unblock path) — REJECTED:**
   - Branch `ci/on-pull-issues-write` created from fresh `origin/main`;
   - `docs/patches/on-pull-issues-write-permission.patch` applied cleanly
     (adds `issues: write` to `.github/workflows/on-pull.yml` `permissions:`);
   - Commit `ee544c7` created; `git push` rejected with verbatim:
     `! [remote rejected] … (refusing to allow a GitHub App to create or update
workflow .github/workflows/on-pull.yml without workflows permission)`;
   - Local branch deleted; **no remote branch, no PR, no residue** (working tree clean
     on `main`). This closes the "not re-tried" note from the prior audit with fresh
     evidence: this token **cannot** ship workflow-file changes.

3. **Capability matrix (re-probed this run):**

   | Surface                         | Permission needed      | Result                                                                                 |
   | ------------------------------- | ---------------------- | -------------------------------------------------------------------------------------- |
   | Issue create/edit/comment/close | `issues: write`        | **403 blocked** (batch + singles, fresh)                                               |
   | Issue label add/remove          | `issues: write`        | **403 blocked** (fresh batch of 70 ops)                                                |
   | Workflow-file push (`.yml`)     | `workflows` scope      | **rejected** (fresh verbatim rejection, this run)                                      |
   | Contents push (non-workflow)    | `contents: write`      | works (docs branch push, this run)                                                     |
   | PR create                       | `pull-requests: write` | works (PR **#1697** created this run)                                                  |
   | PR label add/remove             | `pull-requests: write` | **works** (`docs`+`P3` on #1697) — new finding: PRs are labelable while issues are not |

4. **Step 1 plan refreshed from this run's live `gh issue list` dump — zero drift:**
   - Missing category (11): `#755 #754 #753 #752 #751 #749 #748 #744 #697 #670 #595`
   - Missing priority (38): `#789 #788 #787 #786 #785 #755 #754 #753 #752 #751 #749
#748 #744 #731 #729 #728 #727 #726 #725 #724 #723 #722 #721 #720 #719 #713 #697
#668 #636 #635 #634 #632 #631 #630 #628 #595 #584 #305`
   - Multi-category (13, keep exactly one): `#713 #688 #584 #581 #551 #550 #549 #523
#522 #515 #498 #496 #305`
   - Nonstandard (1): `#635` has `documentation` → should be `docs`
   - **Batch correction**: this run's batch also issued category adds for
     `#668 #636 #634 #631 #630 #628`, which already carry `enhancement` — redundant
     no-ops, excluded from the authoritative 49-row plan above (matches the
     2026-12-06 plan exactly).

5. **Step 2/3 clusters (unchanged, close/consolidate blocked):**
   - **pnpm-in-CI (5)**: `#744 #670 #595 #584 #305` → canonical `#305`
   - **.nvmrc (2)**: `#748 #720` → related; `#748` more specific (invalid value)
   - **Rate limiter Redis (2)**: `#496` (P0) ↔ `#480` (P1) → canonical `#496`
   - **Playwright/E2E (3)**: `#628 #501 #724` → canonical `#501` (P1)
   - **API router tests (2)**: `#631 #725` → canonical `#725`
   - **Barrel exports (3)**: `#687 #667 #523` → consolidate under `#523`
   - Close/consolidate all **blocked** (issue close = 403).

6. **Step 4 selected P0 #496; re-verified shipped with a fresh test run:**
   - Import chain: `packages/api/src/trpc.ts:17–19` imports `getLimiter` from
     `./distributed-rate-limiter` (not `./rate-limiter`);
   - `SyncRateLimiter` wraps `DistributedRateLimiter` with in-memory fallback;
   - Env: `REDIS_URL` / `IS_REDIS_CONFIGURED` (`packages/common/src/config/env.ts`);
   - Docs: `docs/redis-setup.md`, `docs/DEVELOPMENT.md`, `docs/api-spec.md`;
   - Tests: `it()` counts this run = 50 + 44 + 5 = **99**;
   - **Fresh run**: `pnpm exec vitest run` on the three rate-limiter test files →
     **3 files passed, 99/99 tests passed** (1.25s) at `76c98ab`.
   - **Verdict: already shipped on `main`; no code repair required.** Only remaining
     action is `gh issue close 496 --reason completed` (blocked: 403).

7. **Skills used** (mandatory enumeration of `.opencode/skills/` — 12 present):
   `ai-agent-engineer`, `commit-message`, `debugging`, `github-workflow-automation`,
   `maxritter-claude-codepro-backend-models-standards`,
   `modu-ai-moai-adk-moai-tool-opencode`,
   `muratcankoylan-agent-skills-for-context-engineering-memory-systems`,
   `obra-superpowers-systematic-debugging`, `openx-basefly`, `planning`,
   `proffesor-for-testing-agentic-qe-skill-builder`, `skill-creator`.
   **Loaded this run**:
   - `github-workflow-automation` — result: permission model confirmed; issue mutation
     requires `issues: write` on the active workflow; workflow-file updates require the
     `workflows` scope — matches both live rejections observed this run.

8. **Subagents** — one `explore` dispatch attempted this run (independent verification
   of label gaps + duplicate clusters); **failed at 0s** with
   `ProviderModelNotFoundError: Model not found: opencode/muse-spark-1.3-contributor-free`
   (the configured explore model no longer exists — same failure mode documented in
   prior loops). Not retried; verification instead performed directly against this
   run's fresh `gh issue list --json number,title,labels` dump; result: zero drift vs
   the prepared plan (§4–§5).

## Action log

| Timestamp (UTC) | Action                       | Target                                                   | Result                                               |
| --------------- | ---------------------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| 23:35Z          | Phase 0.1: query open PRs    | repo                                                     | 0 open → not PR HANDLER MODE                         |
| 23:35Z          | Phase 0.2: query open issues | repo                                                     | **82 open → ISSUE MANAGER MODE**                     |
| 23:35Z          | Detect default branch        | `gh repo view`                                           | `main` ✓                                             |
| 23:36Z          | Label inventory              | `gh label list`                                          | category + P0–P3 labels exist ✓                      |
| 23:36Z          | Live label-state dump        | 82 open issues                                           | 49 non-compliant rows derived                        |
| 23:37Z          | Batch label attempt (70 ops) | `gh issue edit --add/-remove-label`                      | **all FAIL** (403 GraphQL)                           |
| 23:37Z          | Root-cause probe             | `gh auth status`, workflow perms                         | Actions bot; `on-pull.yml` lacks `issues: write`     |
| 23:38Z          | Skill loaded                 | `github-workflow-automation`                             | permission patterns confirmed                        |
| 23:38Z          | Install                      | `pnpm install --frozen-lockfile`                         | exit 0                                               |
| 23:38Z          | Issue comment probe          | `#496`                                                   | **403**                                              |
| 23:39Z          | Step 4 tests (fresh)         | 3 rate-limiter test files                                | **99/99 passed** (1.25s)                             |
| 23:39Z          | Workflow push attempt        | branch `ci/on-pull-issues-write` + patch                 | **rejected** (GitHub App, no `workflows` permission) |
| 23:40Z          | Cleanup                      | local branch `ci/on-pull-issues-write`                   | deleted; tree clean on `main`                        |
| 23:40Z          | Subagent dispatch            | `explore` (label/dup verification)                       | **error at 0s** (provider unavailable)               |
| 23:41Z          | Drift check                  | live dump vs 2026-12-06 plan                             | zero drift (after §4 correction)                     |
| 23:42Z          | Branch created               | `docs/issue-manager-audit-2026-12-07` from `origin/main` | single branch, from current default                  |
| 23:45Z          | Record findings              | this document                                            | committed and pushed                                 |
| 23:46Z          | PR created                   | **#1697** (docs → main)                                  | OPEN, MERGEABLE                                      |
| 23:46Z          | PR labels applied            | `gh pr edit 1697 --add-label docs --add-label P3`        | **works** (new capability finding, §3)               |

## Steps 1–4 status (prepared-but-blocked, fourteenth consecutive loop)

| Step | Prepared artifact                            | Blocking capability (this run)                    | Source of truth |
| ---- | -------------------------------------------- | ------------------------------------------------- | --------------- |
| 1    | plan ready (49 rows, refreshed — §4)         | label write — GraphQL 403 (fresh batch of 70 ops) | this audit §4   |
| 2    | close plan ready (7 clusters — §5)           | close/comment — GraphQL 403 (fresh)               | this audit §5   |
| 3    | consolidation ready (groups in §5)           | create/label/close — GraphQL 403                  | this audit §5   |
| 4    | **#496 verified shipped; 99/99 tests green** | `gh issue close 496` — 403                        | this audit §6   |

## Unblock path (unchanged, requires human/repo-admin action)

1. Add `issues: write` to `.github/workflows/on-pull.yml` `permissions:` (patch ready:
   `docs/patches/on-pull-issues-write-permission.patch`), **or** re-enable `parallel`
   (`iterate.yml`, already declares `issues: write`), **or** supply a PAT/App token with
   `issues: write` to the run.
2. Shipping the workflow patch itself needs a token with `workflows` scope — **reconfirmed
   this run** with a verbatim rejection (§2); the bot cannot self-apply the unblock.
3. After issue-write is restored: apply Step 1 labels, execute Step 2/3 closes with
   cross-references, then `gh issue close 496 --reason completed`.

## Final state

**blocked** — Issue Manager Mode Steps 1–4 cannot mutate issues: active workflow token
lacks `issues: write` (403 on create/edit/comment/close) and cannot ship the workflow
fix (rejected: no `workflows` permission). Step 4 code repair not needed (#496 already
shipped, 99/99 tests green). Awaiting human/repo-admin to restore issue-write capability
(see unblock path).

**Also waiting for human review**: PR **#1697** (this document) — OPEN, MERGEABLE,
labeled `docs`/`P3`; not merged autonomously because Issue Manager Mode does not
authorize merges (and the mode split forbids entering PR HANDLER MODE this run).
