# Playbook: feature

New or changed behavior. The unit answers one named goal; a task with two goals is
two units.

1. **Scope.** Read the repo's procedure file, `docs/architecture.md` (or the
   orientation doc it names), relevant ADRs/probes, and the code the task
   touches. For work on a shipped surface, run `/kstack:verify-contract`'s first
   seat — a live look at current behavior — before designing. Name the data
   shape before writing logic — state machine over scattered booleans, table or
   registry over branching, typed model over repeated shape assumptions. No
   implicit state machines: every fact gets a named field and named intents in
   that model (the plugin's `AGENTS.md`, "Build advice"). If a design fork is
   genuinely empirical (behavior, timing, output you could observe), settle it
   with a throwaway spike — or commit a probe (`../references/artifacts.md`)
   when the evidence must outlive the session.
2. **Test first where the repo has tests.** A failing test that names the behavior,
   then the implementation — per `../references/testing.md`. Behavior-level
   assertions via public APIs; every new test must be able to name the diff that
   would fail it.
3. **Build in commits.** One commit per coherent checkpoint. Reversible steps can
   proceed without asking; pause on irreversible writes unless the owner
   explicitly instructs otherwise.
4. **Verify via `/kstack:verify-contract` and sync docs.** The check suite is
   the floor; the seat is driving the changed behavior on the real surface — the
   app, the CLI, the endpoint — not a proxy. If the unit changed architecture,
   boundaries, invariants, ops behavior, or landed a PRD phase, update affected
   docs (or add an ADR/ops note per `../references/artifacts.md`) in the same
   unit — rewrite snapshots in place, never append a changelog.
5. **`/kstack:review`** — the independent pass over `BASE..HEAD`, before the PR.
6. **`/kstack:review-loop`** — settle its findings; redesign where a simpler
   shape removes a defect.
7. **`/kstack:open-pr`** — write the PR against BASE, with the review in its body,
   then `review-loop` again for every comment the PR collects.
8. **`/kstack:fix-ci`** on any failed check.
9. **`/kstack:land`** — report merge-readiness; the owner merges unless they
   explicitly instruct otherwise.

**Reply:** what was built, what was chosen and why, open decisions. The PR link.
