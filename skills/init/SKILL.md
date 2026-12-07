---
name: init
description: Bootstrap kstack in a repo — scaffold AGENTS.md, docs/architecture.md, and repo wiring on cold starts, or audit and tidy scattered docs when adopting mid-stream.
---

# Init — cold-start setup and mid-stream adoption

One skill for two entry points: setting up a fresh repo cleanly from scratch, or
bringing a repo with scattered ad-hoc docs into kstack's lean structure without
losing facts.

The target layout and anti-bloat laws live in
`skills/unit/references/artifacts.md`. Read it first.

## Step 0 — inventory and classify

Before creating, moving, or deleting anything, inspect the repo:

- Existing procedure/config files: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`,
  `VERIFY.md`, `.vscode/tasks.json`, `scripts/setup-worktree.sh`.
- Existing markdown files across the repo (root, `docs/`, subpackages).
- Repo plumbing: `.git/info/exclude`, `git status --ignored` (env files, venvs,
  local DBs), package manifests / build & test commands.

Classify the repo into one of three states:

1. **Cold start** — no `AGENTS.md` and no existing docs layout. Proceed to
   Step 1 and Step 2a.
2. **Structured docs already exist** — the repo already has an `AGENTS.md` and a
   deliberate docs structure (e.g. a numbered spine). **Respect it in place**:
   never rename, renumber, or reorganize an existing structured spine. Run
   Step 1 to gap-fill missing kstack wiring only, and stop.
3. **Mid-stream / scattered docs** — existing codebase with ad-hoc markdown
   files spread across the repo root or subdirectories (overlapping `PRD*.md`,
   `DESIGN*.md`, `PITFALLS.md`, `AGENT-HANDOFF.md`, dated status notes,
   duplicate copies). Run Step 1 and Step 2b.

## Step 1 — wire repo plumbing (all modes)

- **`AGENTS.md`:** If absent, scaffold from `templates/AGENTS.template.md`,
  populated with **verified** commands, shipped surfaces, and real constraints
  discovered from the repo — never leave template `<placeholders>` behind. If
  present, gap-fill only missing pointers (e.g. `## Docs` or `## Verification`)
  without overwriting the repo's own rules.
- **`.kstack/` exclude:** Verify `.git/info/exclude` ignores `.kstack/review/`
  (the narrow entry, never `.kstack/` — `.kstack/ledger.jsonl` and
  `.kstack/archive/` commit at `/kstack:land`).
- **Worktree env carry:** If `git status --ignored` shows untracked env a
  worktree will need (`.env*`, `.venv/`, local DBs) and no carry mechanism
  exists, scaffold `scripts/setup-worktree.sh` (symlink secrets, never copy) or
  add a `worktreeCreated` entry via `/kstack:run-commands`.
- **`VERIFY.md`:** If already present, point `AGENTS.md` at it. Otherwise leave
  bootstrapping to `/kstack:verify-contract` on the first unit.

## Step 2a — cold-start docs

- If the repo already has code with a discernible system shape, draft
  `docs/architecture.md` from `templates/architecture.template.md` grounded in
  the actual codebase (present-tense map, target ≤ ~250 lines, no changelog).
- If the repo is empty / pre-code, either write a brief initial
  `docs/architecture.md` naming the planned boundaries or defer it to the first
  feature unit — do not invent architecture that does not exist yet.
- **Never create empty `docs/adrs/`, `docs/prds/`, `docs/probes/`, or
  `docs/ops/` directories.** Each folder appears when its first document earns
  its file.

## Step 2b — mid-stream adoption and cleanup

Moving, distilling, or deleting existing docs is destructive — **propose the
plan and get the owner's approval before changing existing files.**

1. **Classify every existing markdown file** into a clear mapping table:
   - **Keep in place** — `README.md`, `AGENTS.md`, `VERIFY.md`, `LICENSE`,
     external-facing `CONTRIBUTING.md`, or subpackage `README.md` files.
   - **Distill into `AGENTS.md`** — scattered pitfalls, constraints, commands,
     or deploy/merge rules (e.g. `PITFALLS.md`, `SECRET-CHECKS.md`). Preserve
     every real fact; remove the duplicate file once absorbed (or leave a
     one-line pointer if external tooling links to it).
   - **Synthesize into `docs/architecture.md`** — design overviews, system
     shape, boundaries, and invariants rewritten cleanly in present tense
     (≤ ~250 lines, never concatenated verbatim).
   - **Move into typed `docs/` folders** (with `git mv` to preserve history):
     - active/reference specs → `docs/prds/<nnn>-<slug>.md`
     - durable decisions → `docs/adrs/<nnn>-<slug>.md`
     - empirical investigations worth keeping → `docs/probes/<nnn>-<slug>.md`
     - repeatable runbooks → `docs/ops/<slug>.md`
   - **Delete (or archive if requested)** — stale handoffs, superseded status
     snapshots, duplicate conflict copies, one-off scratch plans. Git history is
     the archive; only create an archive folder if the owner asks to retain a
     retired doc on disk.
2. **Pause for owner greenlight** on the mapping table, calling out anything
   ambiguous or potentially still load-bearing.
3. **Execute in clean commits** (inside a branch/worktree when the repo ships by
   PR):
   - Commit 1: `AGENTS.md`, `docs/architecture.md`, and repo wiring.
   - Commit 2: `git mv` / distill / prune approved docs and fix internal links.
4. **Verify:** check that no broken internal markdown links remain, commands in
   `AGENTS.md` match the repo's manifests, and `git diff --check` is clean.

## Report

Summarize: classified state (cold start / structured / mid-stream), what was
scaffolded or wired, what moved/distilled/pruned, and any remaining gaps for the
owner.
