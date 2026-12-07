# Architecture

<!-- Present-tense map of the system as it is today. Rewrite sections in place
     when the shape changes; never append a PR-by-PR changelog (unit history
     lives in .kstack/ledger.jsonl and git; decision rationale lives in
     docs/adrs/). Target <= ~250 lines — if a subsystem needs more depth, split
     out one focused doc and link it from here. -->

## System shape

<What this repo ships, the top-level components/services/packages, and how
requests or data flow between them.>

## Boundaries and invariants

<The load-bearing boundaries — tenancy, auth, custody, state ownership, wire
contracts — and the invariants that must hold across every writer.>

## Data and storage

<Primary data stores, queues, object storage, and where durable state lives.>

## External dependencies

<Third-party services, APIs, or binaries the system relies on and how they are
isolated in tests.>

## Key references

- Repo profile, commands, and constraints: `AGENTS.md`
- Verification contract: `VERIFY.md`
- Decisions: `docs/adrs/`
- Specs: `docs/prds/`
- Probes: `docs/probes/`
- Runbooks: `docs/ops/`
