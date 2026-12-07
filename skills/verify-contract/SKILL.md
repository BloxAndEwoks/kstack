---
name: verify-contract
description: Run the repo's verification contract — check suite plus driving the changed surface on the real path; bootstraps and proves the contract when absent. Use before design and after build.
---

# Verify — the verification contract, run and maintained at the point of use

Cloud sessions get a provisioned VM and learned repo knowledge; locally, what a
session needs to *verify* has to live somewhere discoverable and *stay true*.
This skill owns both — the run and the contract lifecycle — inside the one step
every playbook already routes through. There is no separate policing step; the
run is the police.

## The contract lookup — in priority order

1. **The repo's own `verify-*` skill.** If the repo ships one (e.g.
   `.claude/skills/verify-<project>/` or `.cursor/skills/verify-<project>/`), it
   is the contract — it knows the real surface. Run it as written. Nothing below
   substitutes for it.
2. **A verification contract file** — `VERIFY.md` at the repo root (committed,
   canonical) or `.kstack/verify.md`. The repo's stated answers: how to
   provision, launch, health-check, drive, capture evidence, and clean up. The
   contract is repo knowledge — it belongs in git so every checkout and session
   sees it.
3. **CI workflows** — `.github/workflows/*.yml`. CI is the canonical machine-
   readable "what must pass": the job steps are the check suite. Run them locally
   in the same order.
4. **Build tooling discovery** — `Makefile`, `package.json` scripts,
   `pyproject.toml`, `Cargo.toml`, `go.mod`. Infer install / lint / typecheck /
   test from what exists.

## Contract shape and proof standards

Whether it lives in `VERIFY.md` (`templates/VERIFY.template.md`) or graduates to
a project-local `verify-<app>/` skill with a `features/` map once a product
grows, a real contract carries six operational sections grounded in the repo:

- **Launch** — exact command from an empty data dir (migrations and seed
  included), what *ready* means (usable, not just process-up), and whether two
  instances can run side-by-side (ports, data dirs, profiles).
- **Doctor** — one read-only pre-flight check answering "is this instance worth
  driving?" (right build/version, port owned by us, auth/seed valid).
- **Drive** — real harness recipes using stable handles (ARIA labels, data
  attributes, routes, CLI prompts), never brittle coordinates or tab order. Any
  helper script shipped with the contract is executable and its invocation is
  documented inline.
- **Evidence** — where proof artifacts land and what counts: exercise the real
  user path (never internal setters or test-only endpoints); capture action +
  resulting state + side effects (files written, DB rows, outbound payloads);
  observe what dry-runs actually skip instead of trusting their name.
- **Cleanup** — tear down only what this run started (never kill by process
  name); keep proof artifacts intact.
- **Surfaces (feature map)** — user-POV entries (`Sub-features`, `User path`,
  `Drive recipe`, `Gotchas`). Never weaken a journey to pass around missing seed
  data — fail the journey and record the missing precondition in `Gotchas`. Do
  not cherry-pick one convenient entry point when the map lists others.

## Two seats

- **Before design** — for work on a shipped surface: read the touched surfaces'
  mapped recipes and take a live look at current behavior where that is
  genuinely informative. Design from how the product behaves today, not from
  memory.
- **After build** — run the repo-level smoke/check suite first, then drive the
  unit's changed surface the way its consumer meets it: the app, the CLI, the
  endpoint, the rendered doc. "Inconclusive" or wrong-surface is not a pass.

## Runtime invariants (hold on every drive)

- **Doctor before driving and after any surprise.** Run `Doctor` before the
  first drive, on each fresh session, and again after any failed drive. When the
  process looks healthy but UI/app state is wedged, reset to a known state or
  relaunch rather than hoping.
- **Clean up failed iterations too.** Tear down residue from aborted or failed
  drives so stranded processes, ports, and containers do not accumulate.
- **Evidence survives cleanup.** After teardown, confirm proof artifacts still
  exist at their named location — a cleanup that deletes the proof fails
  verification.
- **Honest limits.** Mark a surface `verified-unreachable` only with the
  concrete prerequisite (auth, entitlement, OS, external state) and the route
  attempted — if the contract omitted that prerequisite, that is drift. When
  verified in a stand-in (container vs. fresh VM, local stack vs. production),
  list the setup steps the stand-in hid.

## The contract lifecycle — inside the run

**Absent → bootstrap and prove.** When the lookup chain bottoms out at tooling
discovery and the repo has a shipped surface (a dev/serve/CLI entry point
exists), write `VERIFY.md` at the repo root from `templates/VERIFY.template.md`
(launch, doctor, drive, evidence, cleanup, check suite, and the one surface this
unit touched). Then **execute it end-to-end once** (`launch → doctor → drive the
touched surface → capture evidence → cleanup → confirm evidence survived`)
before committing it — an unexecuted contract is a draft, not a deliverable. A
repo that cannot state how to launch its own surface is a finding about the
repo — say so and fix it here.

**Present → health-check first.** Before driving, run `Doctor` and verify the
named entry points still exist. The health check is a command, not a walk.

**Drift → the fork.** A failed recipe is a fork, never an edit-and-move-on:
- *Recipe wrong* (the product works, the contract is stale) → fix the recipe,
  re-drive live to prove the fix, note the update.
- *Product wrong* (the contract is right, the product moved) → a finding into
  `/kstack:review-loop` triage, or straight back into the unit's fix.

**Drift off the unit's path → sweep once, don't absorb silently.** A dead
recipe on a surface the unit never touched means the contract's staleness is
unbounded — drive the whole contract in this unit, repair the dead recipes,
and record the sweep in the ledger row's `surfaces_verified` so "last full
sweep" stays queryable. Drift blocking the unit's own verification path is
always fixed in-unit — it is the unit's evidence. Product breakage the sweep
surfaces becomes findings or a follow-up unit, not silent fixes.

**Bounded by contact.** The contract grows one surface at a time — only surfaces
a unit actually touched earn entries. Never enumerate the whole product up
front; a repo that wants a full enumerated map graduates `VERIFY.md` into a
project-local `verify-<app>/` skill with a `features/` directory.

## Output

Report per seat: what was driven, on which surface, with what outcome — real
paths, observed state, and side effects, never command names alone. Note the
contract action taken (`bootstrapped` / `healthy` / `recipe-fixed` /
`product-finding`) and any `verified-unreachable` or stand-in limits.
Verification language lands in the PR's `## Verification` section verbatim.
