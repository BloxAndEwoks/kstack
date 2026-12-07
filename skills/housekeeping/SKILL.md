---
name: housekeeping
description: Clean up unit residue and repo/machine cruft — merged worktrees and clones, gone branches, stale .kstack/review files, stopped containers/caches, and lightweight docs-hygiene checks.
---

# Housekeeping — repo and environment hygiene

Units leave residue: merged worktrees and temporary clones, stale branches,
leftover `.kstack/review/` working sets, stopped containers or test runtimes,
and slowly drifting docs. Sweep what is clearly spent; leave anything ambiguous
for human eyes.

## Safe vs. needs eyes

Classify before deleting — never guess when work might still be live:

- **Safe to clean:**
  - Clean worktrees or temporary clones (`git status --porcelain` empty, no
    unpushed commits) whose branch is merged or whose PR is `MERGED`/`CLOSED`.
  - Local branches already merged into the base branch (`git branch -d`).
  - Stale `.kstack/review/` scratch files for PRs that are already merged or
    closed (their durable record lives in `.kstack/ledger.jsonl` and
    `.kstack/archive/`).
  - Stopped ephemeral containers, dangling images, or aged build caches that
    clearly belong to finished runs.
- **Needs eyes (stop and ask, never delete silently):**
  - Any worktree, clone, or scratch directory with uncommitted changes,
    untracked files, unpushed commits, or an `OPEN` PR.
  - Unmerged branches or squash-merged branches that require force-deletion
    (`git branch -D`).
  - Running containers, active dev/test services, or persistent/named data
    volumes.
  - Stray files or ad-hoc scripts whose owner intent is unclear.

## What to inspect (adapt to scope)

Scale to the ask — a quick pass after a merged unit only touches that unit's
footprint; a broader sweep covers the repo and surrounding workspace:

1. **Worktrees and temporary clones.** Check `git worktree list` and any
   sibling or isolated clone directory the repo/workspace uses. Remove clean,
   merged entries (stepping outside any directory before removing it) and run
   `git worktree prune`.
2. **Git branches and refs.** `git fetch --prune`; prune merged branches with
   `git branch -d` and list gone or squash-merged branches that need
   confirmation.
3. **`.kstack/review/` scratch.** Drop working-set files for PRs already
   archived/closed.
4. **Runtime and container cruft.** Where the repo uses containers, local
   databases, or build caches (e.g. Docker, testcontainers, compose stacks),
   inspect reclaimable vs. active resources first and prune only stopped,
   dangling, or clearly stale artifacts.
5. **Lightweight docs-hygiene lint (read-only).** Surface drift rather than
   silently rewriting docs:
   - Orientation docs (e.g. `docs/architecture.md`) creeping into append-only
     changelogs instead of bounded present-tense maps.
   - Uncategorized markdown files accumulating at repo root outside the repo's
     convention (suggest `/kstack:init` if docs have become scattered).
   - Broken relative links in `AGENTS.md` or `docs/`.

## Report

Keep it brief: what was removed (and space/count reclaimed), what was skipped
as *needs eyes*, and any docs-hygiene warnings worth noting.
