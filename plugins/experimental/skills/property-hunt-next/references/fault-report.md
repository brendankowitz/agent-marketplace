# Fault report template

One file per confirmed fault: `faults/NNN-<slug>.md`, numbered by severity, then by
discovery. The file is written to be handed to `implement-task-next` as a sub-task brief,
so it must stand alone.

```markdown
# NNN: <rule broken, as a sentence> (<severity>)

**Invariant:** INV-n: <sentence> (source: <ADR or file path>)
**Property:** P-n: <property sentence>
**Commit:** <sha>   **Level:** <level>   **Verified:** <independent | parent only>

## Counterexample
<the shrunk input or operation sequence, exactly as the library reported it>

## Reproduce
In a clean checkout or worktree at `<commit>`, apply the run's `uncommitted.patch` (if it is
not empty; it holds the user's uncommitted changes the hunt included), then
`properties.patch`, each with `git apply`, then run:
<the exact command, including the seed>
Test: `<path>::<name>`

## What happens
<observed behavior, and what a user or caller experiences>

## Why it is reachable
<path from the boundary to the failing code, with path:line>

## Fault injected
<none, or the fault and the seam used>

## Fix direction
<where the rule should be enforced and why there; no code>

## Regression test
Adopt `<test name>` from `properties.patch`. It fails today and must pass after the fix,
without changing the property or its generator.
```

Severity guide:

| Severity | When |
|---|---|
| critical | Money, data loss or corruption, or a permission rule broken on a common path |
| high | A confirmed invariant broken on a reachable path users will hit |
| medium | Broken only under an injected fault the system is expected to survive, or on an uncommon path |
| low | Broken only at an extreme input that is reachable but unlikely |
