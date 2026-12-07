---
name: housekeep
description: Clean up dangling worktrees, merged branches, stale .kstack/review files, stopped Docker/testcontainers cruft, and run a lightweight docs-hygiene lint. Use at unit close or on 'clean up' / 'housekeep'.
---

# Housekeep — repo and machine hygiene

Units leave residue: merged worktrees and sibling clones, gone branches,
stopped testcontainers and Docker build cache, old `.kstack/review/` scratch
files, and drifting docs. This skill sweeps it cleanly without touching active
or uncommitted work.

## The nevers

- **Never delete dirty worktrees or unpushed commits** without explicit owner
  approval. Always check `git status --porcelain` and unpushed commits first.
- **Never delete branches with an `OPEN` PR.**
- **Never stop or prune running Docker containers** or named persistent local
  infrastructure volumes (e.g. long-lived Postgres/MinIO CI services) without
  asking.
- **Never force-delete (`git branch -D`)** without showing why (e.g. a
  squash-merged branch whose PR is `MERGED`) and confirming.

## Two modes

### 1. Unit-close (fast — after a PR merges)

Run when closing out a single merged unit:

1. **Stale review state:** remove `.kstack/review/<pr>.json` (and its watch
   snapshot) once the unit's record is committed in `.kstack/ledger.jsonl` and
   `.kstack/archive/`.
2. **Unit containers:** stop/remove any ephemeral compose stack or container
   started by this unit.
3. **Branch & worktree:** if the PR is `MERGED` and the worktree/clone is clean
   with no unpushed commits:
   - remove the worktree (`git worktree remove <path>`) or merged sibling clone
     (step outside it first), then `git worktree prune`;
   - prune the local branch (`git branch -d <branch>`, or confirm `-D` if
     squash-merged).
4. **Docs lint (this repo):** run the lightweight check below and report any
   warnings — do not silently rewrite docs during cleanup.

### 2. Full sweep (standalone `/kstack:housekeep`)

Run periodically or when a repo / machine has accumulated cruft:

1. **Worktrees and sibling clones (`git worktree list` + `~/worktrees/`):**
   Inspect each worktree/clone for this repo (or all repos if asked) and bucket
   it:
   - **Safe to remove:** clean tree (`git status --porcelain` empty), no
     unpushed commits, and branch is merged into `main` or its PR is
     `MERGED`/`CLOSED`.
   - **Needs eyes:** dirty tree, unpushed commits, open PR, or standalone
     scratch scripts/dirs.
   Present the bucketed summary (count and paths) before deleting unless the
   owner already asked to prune all merged/clean entries.
2. **Git branches & refs:**
   ```bash
   git fetch --prune
   git worktree prune
   git branch -vv   # spot ': gone]' and merged branches
   ```
   Delete safely-merged branches with `git branch -d`; list squash-merged or
   unmerged `: gone]` branches for owner sign-off before `-D`.
3. **`.kstack/review/` scratch:** remove local `.kstack/review/*.json` files
   whose PR is already `MERGED` or `CLOSED` (archived records live in
   `.kstack/archive/`).
4. **Docker & testcontainers (when Docker is running):**
   Run `docker system df` first to show reclaimable space, then propose/run:
   - `docker container prune -f` (stopped containers only — never running ones);
   - `docker image prune -f` (dangling/untagged images);
   - `docker builder prune --filter "until=168h" -f` (week-old build cache);
   - unused anonymous volumes only after confirming no stopped persistent DB
     volume is caught (`docker volume ls -f dangling=true` first).
5. **Lightweight docs-hygiene lint (read-only report):**
   - **`docs/architecture.md` size:** flag if > ~250 lines (should stay a
     present-tense map, not an append-only changelog).
   - **Stray root `.md` files:** flag markdown files at repo root outside the
     standard set (`README.md`, `AGENTS.md`, `VERIFY.md`, `LICENSE`,
     `CONTRIBUTING.md`, `PHILOSOPHY.md`) — suggest `/kstack:init` if scattered
     docs have accumulated.
   - **Broken relative links:** check relative markdown links in `AGENTS.md`
     and `docs/` point to existing files.

## Report

Summarize in four short lines:
- **Removed:** worktrees/clones, branches, `.kstack/review/` files, Docker
  space reclaimed (if run).
- **Skipped (needs eyes):** anything dirty, unpushed, or open.
- **Docs lint:** clean, or the specific warnings (oversized orientation doc,
  stray root `.md` files, broken links).
- **Remaining:** anything left for the owner's decision.
