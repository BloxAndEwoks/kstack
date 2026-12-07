# Documentation contract — layout, templates, and anti-bloat laws

A repo's durable knowledge has two layers:

1. **The record layer** (at repo root / `.kstack/`):
   - `AGENTS.md` — repo profile: commands, machine constraints, build principles,
     merge policy, and docs pointer.
   - `VERIFY.md` — living verification contract (self-bootstrapped and
     health-checked by `/kstack:verify-contract`).
   - `.kstack/ledger.jsonl` + `.kstack/archive/` — unit history and deferred
     findings, written automatically at `/kstack:land`.
2. **The `docs/` layer** (default for cold-start repos; repos with an existing
   documented structure keep theirs — repo rules outrank the plugin):
   ```text
   docs/
     architecture.md           # bounded present-tense map (NOT a changelog)
     adrs/                     # 001-<slug>.md — durable decisions (on demand)
     prds/                     # 001-<slug>.md — multi-unit specs (on demand)
     probes/                   # 001-<slug>.md — durable empirical evidence (on demand)
     ops/                      # <slug>.md     — repeatable runbooks (on demand)
   ```

Empty subfolders are never created up front. Each directory appears when the
first artifact earns its file.

## When each artifact earns its file

| Artifact | Template | Default path | Write it when | Never when |
|----------|----------|--------------|---------------|------------|
| **Architecture map** | `templates/architecture.template.md` | `docs/architecture.md` | The repo has a real system shape worth orienting a fresh session to; update in place when components, boundaries, or invariants change | You are logging what a single PR did — unit history belongs in `.kstack/ledger.jsonl` and git |
| **PRD** | `templates/PRD.template.md` | `docs/prds/<nnn>-<slug>.md` | Feature-level scope: multiple consumer-visible requirements, acceptance journeys, or multi-PR phases needing an owner-visible contract before code | A fix, chore, or single requirement — the PR body carries it |
| **ADR** | `templates/ADR.template.md` | `docs/adrs/<nnn>-<slug>.md` | The unit changes architecture, dependencies, deployment, data model, or security posture — future sessions will need the *rejected alternatives* | The choice is local and reversible — a commit message suffices |
| **Probe** | `templates/probe.template.md` | `docs/probes/<nnn>-<slug>.md` | An empirical investigation settles a non-trivial design, migration, perf trade, or external-system assumption that future sessions would otherwise re-test or doubt | A quick local check during scoping — keep that a throwaway spike and do not commit it |
| **Ops note** | `templates/ops-note.template.md` | `docs/ops/<slug>.md` | A repeatable procedure (deploy sequence, incident runbook, secret rotation, environment topology) exceeding a one-line constraint | A single constraint or command — that belongs in `AGENTS.md` |

## Spike vs. probe vs. premortem

Keep these three distinct:

- **Throwaway spike** — an ephemeral command or script run during scoping to
  observe real behavior instead of guessing. Not committed.
- **Written probe** (`docs/probes/<nnn>-<slug>.md`) — committed empirical
  evidence (`Question → Decision → Method → Results → Interpretation →
  Reproducibility`) when the findings must outlive the session.
- **Premortem** — adversarial failure-mode analysis (via your `premortem` skill)
  before high-cost boundaries (new state, new boundary, migration, public
  contract). Complements a probe; does not replace one.

## Anti-bloat laws

- **One home per fact.** Commands live in `AGENTS.md`, verification recipes in
  `VERIFY.md`, unit history in `.kstack/ledger.jsonl`, current system shape in
  `docs/architecture.md`, decision rationale in `docs/adrs/`. Cross-link across
  homes rather than restating.
- **Rewrite snapshots in place; never append changelogs.** `docs/architecture.md`
  stays a present-tense map (target ≤ ~250 lines). When a new ADR supersedes an
  older one, mark the old ADR `superseded by ADR-<nnn>` and update
  `docs/architecture.md` in place.
- **No static boilerplate.** Do not scaffold empty indices, glossaries, reading
  guides, or repo-local template mirrors — `AGENTS.md` and `docs/architecture.md`
  orient the reader, and templates live in the `kstack` plugin.
- **Git history is the archive.** Delete obsolete handoffs, scratch plans, and
  superseded status notes instead of keeping a graveyard folder, unless the
  repo's own rules maintain an archive directory.

## Deferred work

Two granularities, two homes:

- **A deferred finding** (this PR should have fixed it, or accepted risk for now)
  → `finding_dispose` with `deferred("named trigger")` — lives in the store and
  lands in `.kstack/ledger.jsonl`.
- **A deferred product scope** (a whole feature/PRD postponed) → the PRD with
  `Status: deferred` + a named trigger, or a GitHub issue — whichever the repo
  uses for backlog. Do not invent a third place.

## The rule underneath

An artifact earns its file when a future session would be measurably worse
without it. Every document above is *retrievable* knowledge — the question each
one answers is asked weeks later by someone who was not there. If the answer
lives fine in the PR body, the ledger row, or `AGENTS.md`, the file does not
earn itself.
