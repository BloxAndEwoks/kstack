# Agent Instructions

This is the repository profile — what this repo knows about itself that no code
or plugin can carry. kstack supplies the loop (`/kstack:unit`); this file is the
authority on this repo's specifics.

## Commands

```bash
# <install/build command>
# <test command>
# <lint/typecheck commands>
```

## Verification

The verification contract lives at `VERIFY.md` (committed) — `/kstack:verify-contract`
bootstraps it on first use and health-checks it on every use. The real surfaces
this repo ships and how to drive them: <list them>.

## Docs

- `docs/architecture.md` — bounded present-tense map of the system shape,
  boundaries, and invariants. Rewrite in place when shape changes; never append
  a PR-by-PR changelog.
- On-demand folders (created only when the first document earns its file):
  `docs/adrs/` (`NNN-<slug>.md`), `docs/prds/` (`NNN-<slug>.md`), `docs/probes/`
  (`NNN-<slug>.md`), `docs/ops/` (`<slug>.md`).
- Follow the plugin's `skills/unit/references/artifacts.md` for when each earns
  its file and for the one-home-per-fact rule.

## Records

Each landed unit appends a row to the committed `.kstack/ledger.jsonl`
(findings, mechanisms, dispositions, verdict, verified surfaces) and archives
its full finding set to `.kstack/archive/` — the queryable index over units.

## Machine constraints

Facts the code does not show — append the next one the first time it bites:

- <e.g. "the deploy target pins Python 3.11; the dev venv runs 3.13">
- <e.g. "X mutates process-global state — no thread-level parallelism">
- Owner-only operational actions (e.g. production migrations, destructive DB
  commands, production switches) stay with the owner unless the owner explicitly
  instructs otherwise.

## Build principles

- **No implicit state machines.** Every fact lives in the explicit model as a
  named field changed by named intents; behavior-bearing state in a ref,
  timer or promise beside it, or a status that exists only as an inference,
  is a defect (the kstack plugin's `AGENTS.md`, "Build
  advice"). Quick review fixes included.
- <add this repo's own principles below; never remove one to make room>

## Tests

Follow the testing doctrine in the kstack plugin
(`skills/unit/references/testing.md`): tests verify behavior at the public
surface, regression tests are proven to fail on unfixed code, and the AI failure
modes listed there are checked before a test counts.

## Merging

Merging is the owner's act unless the owner explicitly instructs otherwise. By
default, the agent opens the PR and stops; `/kstack:land` reports
merge-readiness. <State deploy implications — e.g. "main deploys via Railway" —
here.>
