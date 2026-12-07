# Verification contract

<!-- Committed repo knowledge, written for a cold agent. Grows one surface at a
     time as units touch them. When the map outgrows one file, graduate it to a
     project-local verify-<app>/ skill with a features/ directory. -->

## Launch

- **Command:** `<exact command that boots from an empty data dir, incl. migrations/seed>`
- **Ready when:** `<usable state signal — not just process-up>`
- **Isolation:** `<can two instances run side-by-side? ports, data dirs, profiles, or single-instance warning>`

## Doctor

`<one read-only check proving this instance is worth driving: right build/version, port owned by us, auth/seed valid>`

## Drive

`<harness and invocation — prefer stable handles (ARIA labels, data attributes, routes, CLI prompts) over coordinates or tab order>`

## Evidence

- **Location:** `<where proof artifacts go; must survive Cleanup>`
- **Proof standard:** exercise the real user path (never internal setters or test-only endpoints); capture action + resulting state + side effects (written files, DB rows, outbound payloads).

## Cleanup

`<how to stop only what this run started — never kill by process name; run after failed iterations too; never delete Evidence>`

## Check suite

```bash
# <ordered check commands matching CI>
```

## Surfaces

<!-- Add one entry per touched surface; never weaken a journey to pass around missing seed data. -->

### <Surface / feature name>

- **Sub-features:** `<what belongs under this surface>`
- **User path:** `<how a real user reaches and uses it>`
- **Drive recipe:** `<exact steps / commands / selectors and observable end state + side effects>`
- **Gotchas:** `<preconditions, seed gaps, stand-in limits, known quirks>`
