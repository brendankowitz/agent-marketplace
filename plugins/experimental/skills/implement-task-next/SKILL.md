---
name: implement-task-next
description: >
  Implement tasks using appropriate coding agents with continuous build verification.
  Use when user provides a task to implement.
  Delegates to the levelled coding agents by tier, tracks progress in a
  compaction-proof ledger, checks it has confirmed invariants before coding,
  and runs a bounded implement-build-test-review-fix loop.
---

> **Experimental.** This is the in-development successor to `implement-task`. It may
> change or disappear without notice. The stable version ships in the `build` plugin.

# Implement and Iterate Task

Implement tasks using appropriate coding agents with continuous build verification.

**Usage**: When user provides a task to implement

## Instructions

- Respect AGENTS.md (and Claude.md if it exists)
- Use MCP servers to assist
- Always use modern language syntax when possible
- Never fix code yourself as coordinator — dispatch it. Coordinator fixes
  pollute your context and skip review.
- Hand artifacts to subagents as **file paths** under the run's
  `./agent-working/<task-slug>/` directory, not pasted content. Anything you
  paste into a dispatch stays in your context for the rest of the session.

## Ledger

Your conversation memory does not survive compaction; a file does. Each task
run owns a directory under `./agent-working/<task-slug>/` at the repo root —
home to the ledger and any briefs, reports, or diff packages you hand to
subagents.

`<task-slug>` is derived, never invented: kebab-case the plan file's basename, or
if there is no plan file, the first few words of the task as the user stated it
(`add-retry-backoff`). Derive it the same way every time — a resumed run that
picks a different slug will not find its own ledger, which defeats the point.

Before writing anything, make the workspace self-ignoring — it excludes itself
without touching any tracked file. Run whichever matches your shell:

```bash
mkdir -p ./agent-working/<task-slug> && printf '*\n' > ./agent-working/.gitignore
```

```powershell
New-Item -ItemType Directory -Force ./agent-working/<task-slug> | Out-Null
Set-Content ./agent-working/.gitignore '*'
```

Create the ledger at `./agent-working/<task-slug>/progress.md` with its identity
as the first lines, so a ledger you find later can prove it is yours and can
tell you which model column the run committed to:

```
# ledger — task: <task description or plan file path>
# models: copilot-recommended (default)
# resolved: fast=<luna-id>, standard=<sonnet-id>, deep=<opus-id>, principal=<astra-id>, reader=<luna-id>
# invariants: confirmed — docs/features/payments/adr-2612-retry.md (INV-1..INV-3)
```

See [Model Selection](#model-selection) for what goes on the `models:` line and
[Invariant Readiness](#invariant-readiness) for the `invariants:` line.

Then append one line per state transition, in this grammar:

```
Task 3: started (base a1b2c3d)
Task 3: complete (commits a1b2c3d..d4e5f6a, review clean)
Task 4: started (base d4e5f6a)
Task 4: minor (deferred): magic number in retry backoff
Task 4: fix round 2/5 (1 addressed, 1 open — missing null guard; commits d4e5f6a..b7c8d9e)
Task 4: complete (commits d4e5f6a..b7c8d9e, 1 deferred)
Task 5: started (base b7c8d9e)
Task 5: parked — reviewer flagged duplicate helper — ruling: matches existing file convention
Task 5: complete (commits b7c8d9e..e1f2a3b, 1 parked)
Task 6: started (base e1f2a3b)
Task 6: BLOCKED — schema change contradicts the plan's stated migration order
```

Write the `started` line **before** dispatching the implementer — it carries the
`BASE` the review diff is cut from, and it is the one value a compaction between
implement and review would otherwise destroy.

Every entry names its commits — the ledger is an index over git, not a copy of
it. On resume, trust the ledger and `git log` over recollection. Read each task's
lines in order and resume from its **last** line:

| Last line | Meaning | Resume action |
|-----------|---------|---------------|
| `complete` | done | do not re-dispatch |
| `BLOCKED` | needs a human ruling | stop and report |
| `fix round R/5` | mid-loop | resume at round R+1; at `R = 5` the cap is spent — go straight to adjudication |
| `started` | dispatched, outcome unknown | diff `base..HEAD`; empty → re-dispatch, non-empty → resume at review |
| `minor (deferred)` / `parked` | annotation only, never terminal | keep reading backwards for the real state, and treat it as `started` if none follows |

The invariant gate is run-level, not per task: if the last `# invariants:` header line is
`pending`, check whether the answer has arrived; until it has, dispatch no sub-task the gap
touches (see [Invariant Readiness](#invariant-readiness)).

Only `complete` and `BLOCKED` end a task. A ledger whose identity line names a
different task, or a sibling directory, belongs to another run — leave it alone
and start your own.

Nothing leaves the loop silently: findings that are not fixed are deferred,
parked with a ruling, or BLOCKED — always as a ledger line.

Note that `git clean -fdx` will destroy `agent-working/` since it is ignored
scratch; if that happens, recover from `git log`. Delete the run's directory once
the final review is clean and its residuals are adjudicated — git history is the
record from then on.

## Model Selection

Use the least capable tier that can do the job. **Always name the model
explicitly** — omitting it inherits the session model, usually the most
expensive one.

Tiers are the same four everywhere. **Copilot recommended** is the mixed-family
default on Copilot CLI; the provider-specific columns remain explicit alternatives.
Claude Code uses Anthropic only. These are recommended starting points, not a
claim that one lineup is best for every task or cost target.

| Tier | Dispatch | Copilot recommended | Anthropic | GPT | Use for |
|------|----------|---------------------|-----------|-----|---------|
| Fast | `build:fast-coding-agent` | Luna latest @ xhigh | Haiku latest @ high | Luna latest @ xhigh | 1-2 files, complete spec, transcription, build-error fixes |
| Standard | `build:coding-agent` | Sonnet latest @ high | Sonnet latest @ high | Terra latest @ high | multi-file integration, pattern matching, debugging |
| Deep | `build:complex-coding-agent` | Opus latest @ high | Opus latest @ high | Sol latest @ medium | architecture, design judgment, broad codebase reasoning |
| Principal | `build:principal-coding-agent` | Astra latest @ high | Fable latest (Opus latest where the host has no Fable) @ high | Astra latest @ high | whole-system reasoning, cross-cutting change, and escalation after a lower tier has failed |

The table names model **families**, not ids, so it does not go stale when a new
model ships. **Resolve "latest" in the host, at dispatch time:**

- **Claude Code:** pass the family alias (`haiku`, `sonnet`, `opus`, `fable`).
  Claude Code maps it to its current model for that family, and the agents'
  frontmatter already names the alias.
- **Copilot CLI:** name an exact id at dispatch, chosen from the host's own
  model list (the dispatch tool's model choices or `/model`): the newest member
  of the family, e.g. the highest `claude-opus-*` or `gpt-*-sol`. Compare
  version numbers numerically (`5.10` is newer than `5.9`), and prefer the plain
  id over variants (`-preview`, `-fast`, `-mini`, `-1m`) unless the tier calls
  for one. **Never pass the family word itself:** a frontmatter alias fails to
  dispatch on Copilot, and a dispatch-time alias does not select the tier (see
  [Picking the column](#picking-the-column)). If the list has no member of a
  family, use the fallback the table names and say which you chose. If no
  fallback is named or available, stop and ask for an available replacement;
  never silently inherit the session model.

Resolve all four tiers and the reader once, when the run starts, and record them in the
ledger header (below), so a resumed run reuses the same ids instead of
re-resolving to a model that shipped mid-run. On Claude Code, record the
aliases themselves: the host maps them, so the pin only holds on hosts that
take exact ids.

**Effort runs inverse to tier on the GPT column through Deep, and that is
deliberate** — it aims to trade smaller models' thinking time against larger
models' cost. The Anthropic column is flat high; Copilot recommended uses xhigh
for Fast and high for the other tiers. Principal uses high in every column:
it is the escalation tier, so choose it deliberately.

Effort is a *dispatch-time* argument, so it applies only where the host exposes
one. Copilot CLI does, for every column — pass it alongside the model. Claude
Code has no per-subagent effort field, so there is nothing to pass and the tier
does all the work. Do not substitute prompt incantations for the missing knob.

### Reading without spending context

`build:bulk-reader` uses Luna latest @ xhigh on Copilot, regardless of the selected
column; resolve it to an exact id and pass the model and effort at dispatch.
Claude Code keeps Haiku via its frontmatter, without a per-subagent effort field.
Luna is a quality-first reader recommendation, not a cheapest-model guarantee.
It answers a question about a set of
files and returns prose plus `path:line` refs, so the files fill its context
instead of yours. **Both the primary coordinator and delegated implementers
may use it** to understand code they are not about to change. The coordinator
puts relevant findings in the implementer's brief; an implementer can ask the
reader directly for additional context. Give it a bounded question and file
paths, then use its cited answer instead of loading the same files yourself.

Not for files an implementer is editing — those need exact content, read
directly. Not worth the round-trip for one small file. The reader supplies
facts, not implementation, debugging decisions, or architectural judgment.

### Picking the column

**Claude Code runs Anthropic models only**, so the column is decided for you and
the agents' frontmatter already pins the alias, which Claude Code honors.

**Copilot CLI defaults to Copilot recommended**, regardless of the session model
(including Auto). Users may explicitly select Anthropic or GPT instead. State
the selected column before the first dispatch and give the user one chance to
override; do not infer a provider column from the session model.

Copilot does honor per-agent `model:`, but not Claude
Code's short aliases — an agent pinned to `haiku` fails to dispatch there — so
naming the model **at dispatch time**, in Copilot's own spelling, is the only
thing that selects a tier. Both halves matter: the alias errors when it comes
from frontmatter and silently resolves to the wrong model when it comes from a
dispatch argument. Record the selection in the ledger and never ask again.
The line is `# models: <column> (default|confirmed)` — column is
`copilot-recommended`, `anthropic`, or `gpt`; use `default` for the host's default
and `confirmed` for an explicit user choice. Below it, written at the same time,
a `# resolved:` line records all four tiers and the reader:

```
# ledger — task: <task description or plan file path>
# models: copilot-recommended (default)
# resolved: fast=<luna-id>, standard=<sonnet-id>, deep=<opus-id>, principal=<astra-id>, reader=<luna-id>
```

A run that resumes after compaction reads the column and the resolved ids off
those lines rather than re-asking or re-resolving. Honor older
`anthropic (inferred)` / `gpt (inferred)` headers too; the new default does not
switch an existing run's column or tier ids. If the column line is missing,
append the host's default. If resolved ids are missing, resolve only the missing
entries using the recorded column and the host's reader rule, preserving every
existing id. Append the complete header-format line (the last `# models:` /
`# resolved:` line wins). A legacy ledger without `reader=` gains that entry
without changing its four tiers. Do not ask again about column selection on
resume. If a pinned id is no longer available, stop and ask for a replacement
instead of silently switching models.

**Turn count beats token price.** The cheapest tier routinely takes 2-3× the
turns on multi-step work, costing more overall. Standard is the *floor* for
reviewers and for implementers working from prose. Drop to Fast only when the
task text contains the code to write, or the change is a single-file mechanical fix.

**Reviews** scale to the diff's risk, not to a fixed tier: small mechanical
diff → Fast/Standard; subtle concurrency or security change → Deep. The final
whole-branch review is always Deep.

**Who reviews.** Prefer a dedicated reviewer if one is installed —
`pr-review-toolkit:code-reviewer` for general quality, or
`review:well-architected-agent` for architectural risk. Both live in other
plugins, so neither is guaranteed present. If neither is available, dispatch a
general-purpose subagent at the tier above and give it the review brief
explicitly: the diff, the task's requirements, the invariants, and an instruction
to return spec-compliance, quality and invariant verdicts separately. Never let the
implementer review its own work.

## Invariant Readiness

Tests written from the code check what the code does, not what it must do. Invariants are
the rules that must always hold ("a payment is captured at most once per order"); they are
domain decisions, and a model guessing them is the weakest link in the loop. So before the
first implementation dispatch, check that the run has the invariants it needs. This is a
gate, not a formality: an empty or vague list is a finding.

### 1. Gather

Look, in order, for invariants that cover the task:

1. The brief or plan you were given, including anything the dispatcher passed.
2. The ADR the task implements: the `## Invariants` table in
   `docs/features/<feature>/adr-*.md` or `docs/adr/`.
3. The feature's investigations (`docs/features/<feature>/investigations/`).
4. An `## Invariants` section in `AGENTS.md`, `CLAUDE.md` or
   `.github/copilot-instructions.md`.
5. The issue's or PR's acceptance criteria. These are not invariants, but they often imply
   them; treat what you derive from them as `proposed`.

Use `build:bulk-reader` for this when the sources are large.

### 2. Decide whether the task needs them

Invariants are **required** when the task changes behavior that involves money, quantities
or balances, identity or permissions, state transitions, persistence or data integrity,
concurrency or retries, parsing or serialization, or a public API contract.

They are **not required** for documentation, configuration, build or dependency fixes,
test-only changes, and mechanical refactors that keep behavior. For a refactor, the
invariant is "observable behavior is unchanged", and the existing tests are its check:
record that, and require them to pass before and after.

### 3. Judge sufficiency

The run has what it needs when every behavior the task changes is covered by at least one
invariant that is:

- **About behavior**, not implementation ("never charges twice", not "uses a lock").
- **Checkable**: a test could fail if it broke. "The service is robust" is not.
- **Confirmed**: marked `confirmed` in an ADR or investigation, stated by the user, or
  passed to you as confirmed by whoever dispatched you. Your own inference is `proposed`
  until one of those confirms it.
- **Consistent**: no two contradict, and none contradicts the plan.

If they suffice, write them to `./agent-working/<task-slug>/invariants.md` (ID, sentence,
source, **verified by**, and the sub-tasks they apply to), add the header line, and continue.
**Verified by** comes from the ADR's column when there is one: `property test`,
`example test`, `type or schema`, or `review only`. Invariants from other sources default to
a test.

The `# invariants:` header line takes one of four forms. Each change of state **appends** a
new line; the last one wins, as with `# models:`.

```
# invariants: confirmed — <source path | user | dispatcher: <who>> (INV-1..INV-n)
# invariants: waived — <who>: <their words>
# invariants: n/a — <reason, e.g. docs-only change>
# invariants: pending — <the gap, in one line>; touches tasks <N, M | all>
```

### 4. Close the gap

If anything is missing, vague, unconfirmed or contradictory, append
`# invariants: pending — ...` to the ledger first, so a compaction cannot lose the gate. Then
run the **invariant analysis**: dispatch `build:coding-agent` (Standard), or
`build:complex-coding-agent` (Deep) when the task touches money, security, concurrency or data
integrity, with the task, the sources found, and these instructions. It writes one scratch
file and edits nothing else; `build:bulk-reader` is not for this, because drafting
invariants is judgment.

> Read the code and docs the task touches. List the rules that must always hold for this
> behavior to be correct, one sentence each, about observable behavior and checkable by a
> test. Prefer domain rules over technical ones. For each, cite the evidence (`path:line`,
> spec or doc) and say what would break if it did not hold. List what you could not decide
> as questions. Do not edit any file except this one. Write the result to
> `./agent-working/<task-slug>/invariants-proposed.md`, every invariant marked `proposed`.

What happens next depends on who started you.

**Started by the user**, who can answer you: show the proposed list and the open questions,
and ask once to confirm, edit or strike. Do not dispatch implementers for the sub-tasks the
gap touches until they answer; sub-tasks it does not touch may proceed. Append the outcome:
`confirmed — user`, or `waived — user: <their words>` if they choose to go ahead without.
Confirmed invariants live only in scratch until someone keeps them: offer to add them to the
ADR's Invariants table, or to the instruction file if there is no ADR.

**Started as a subagent**, by another agent, a parent session, an orchestration skill or a
scheduled run, or anywhere you cannot ask the user directly: do not confirm your own
proposal and do not start implementing. With the proposal written and the `pending` line in
the ledger, end your turn reporting `NEEDS_CONTEXT` to your dispatcher:

```
NEEDS_CONTEXT invariants
Gap: <what is missing, vague, unconfirmed or contradictory>
Proposal: ./agent-working/<task-slug>/invariants-proposed.md
Questions: <the decisions only the domain owner can make>
Ask: confirm, edit or strike each; or waive with a reason and who decided.
```

Under `multi-session-pr-next` this is the child's `BLOCKED(invariants)` message to the parent.
Resume when the dispatcher answers, appending `confirmed — dispatcher: <who confirmed>` or
`waived — <who>: <reason>`. If you cannot tell
whether a person is available to answer you, treat yourself as a subagent.

**On either path, write the outcome before any dispatch it unblocks.** Rewrite
`./agent-working/<task-slug>/invariants.md` with the final set, edits included, each with
its ID, sentence, source (`user`, `dispatcher: <who>`, or the document) and the sub-tasks it
applies to; drop struck proposals. For a waiver, the file records who waived, their words,
and the sub-tasks that proceed without invariants. Implementers and reviewers read this file,
so it must exist and match the last `# invariants:` line.

### 5. Use them

- **Implementer brief:** the invariants in scope, by ID, and the path to `invariants.md`.
  Each one verified by a test gets a test that would fail if it broke; one verified by
  `type or schema` gets that type or constraint, and one verified by `review only` gets
  nothing extra beyond the reviewer's check. When a tested invariant quantifies over inputs
  or sequences ("for any", "at most once", "never"), prefer a property-based test using the
  library the test project already references (FsCheck, CsCheck, Hegel, Hypothesis,
  fast-check and so on). Adding a new test dependency is the plan's or the user's call: without
  that permission, write example tests over boundary inputs and report
  `property test recommended for INV-n`. The report maps each invariant ID to its tests.
- **Reviewer:** adds an invariant verdict (see step 4 of the loop).
- **Deeper hunting (optional):** for high-risk invariants, and when `property-hunt-next` is
  installed, offer to run it at `quick` level on the branch after the last sub-task and
  **before** the Final Review, passing `invariants.md`. It writes fault reports without
  fixing anything; each confirmed fault becomes a new sub-task, with the fault file as its
  brief and its failing property as the regression test, so the fixes go through the loop
  and the Final Review. Started as a subagent, do not run it unasked: report the offer to
  your dispatcher.

## Iteration Loop

Run per sub-task. Record `BASE = git rev-parse HEAD` and write the task's
`started (base <BASE>)` ledger line before dispatching — step 4 needs `BASE`, and
the ledger is the only place it survives.

1. **Implement** — dispatch one implementer (never two in parallel on the same
   files). Give it: where the task fits, its requirements, interfaces from
   earlier tasks it can't know, your resolution of any ambiguity, and the invariants
   in scope with the path to `invariants.md`. Require it
   to end its report with exactly one status line — `DONE`,
   `DONE_WITH_CONCERNS`, `NEEDS_CONTEXT`, or `BLOCKED`. The agents do not emit
   these on their own; you get the contract only by asking for it in the
   dispatch. If a report comes back without one, treat it as
   `DONE_WITH_CONCERNS` and read it closely rather than guessing.

   **Include this ownership and reading contract in every implementation and
   fix dispatch** — the first implementer, fresh implementers in fix rounds
   4-5, and the final fix agent:

   > Implement the task yourself: keep code changes and implementation
   > decisions with you, without delegating them to other agents. You may call
   > `build:bulk-reader` for read-only questions about files you will not edit;
   > provide a bounded question and paths, and use its cited summary. Read files
   > you edit directly. If implementation needs splitting, report that to the
   > coordinator. Stay within the files and requirements this dispatch names; report
   > anything out of scope instead of changing it. Do not push, rewrite
   > history, delete branches, or take external actions (PRs, comments,
   > deployments). Stop when the coordinator tells you to stop.

   This keeps unplanned code changes out of the review diff, preserves
   one implementer per file, and keeps implementation at the chosen tier.
   Read-only bulk-reader calls do not transfer implementation ownership.
   If a task genuinely needs splitting, end the dispatch and split it into
   sub-tasks with their own ledger lines. Implementation parallelism belongs
   to the coordinator; read-only context gathering is available to both.
2. **Build & Test** — the implementer runs the tests covering its change and
   reports the command and its output, plus the invariant-to-test map
   (`INV-2 → OrderTests.Capture_is_idempotent_for_any_retry_sequence`).

   **Mutation check (optional, .NET).** When a sub-task adds or changes tests
   for meaningful logic in C# code, and the `mutation-coverage-next` skill is
   available, tell the implementer to run it scoped to the changed production
   code once the tests pass. It should kill surviving mutants that reflect
   real behavior and record equivalent mutants, so the tests stay "just
   enough" and check meaningful logic. A scoped run cannot prove a test is
   redundant: the implementer reports any new tests that killed nothing in
   scope instead of deleting them. Pruning requires the skill's
   whole-project run, so leave it out of the sub-task unless the plan asks
   for it. If the repository lacks the skill's setup (pinned `dotnet-stryker`
   or a `## Mutation Testing` profile), the implementer skips the check and
   reports it instead of installing tools. Skip the check for non-.NET code,
   wiring-only or trivial changes, and excluded test projects (E2E,
   integration, container). The implementer reports the mutation score and
   any remaining survivors with its test output.
3. **Handle the report:**
   - **DONE** → review
   - **DONE_WITH_CONCERNS** → read them; correctness/scope concerns get
     addressed before review, observations get noted
   - **NEEDS_CONTEXT** → supply it, re-dispatch same model
   - **BLOCKED** → change something: more context, higher tier, or smaller
     pieces. Never force the same model to retry unchanged.
4. **Review** — dispatch a reviewer with the `BASE..HEAD` diff written to
   `./agent-working/<task-slug>/task-<N>-review.diff` and the path to
   `invariants.md`. It must return a spec-compliance verdict, a quality verdict, and
   an invariant verdict: each in-scope invariant is enforced the way `invariants.md`
   says (a test that would fail if it broke, or the named type or schema constraint),
   and nothing in the diff violates one, `review only` ones included. A missing or
   toothless enforcement is Important. Don't pre-judge findings
   ("don't flag X") — let it raise them and adjudicate.
5. **Fix loop** — Critical/Important findings only; Minor findings go to the
   ledger as deferred. Max 5 rounds, each round = one fix plus one *scoped*
   re-review of the fix diff.
   - Rounds 1-3: resume the same implementer with the findings verbatim
   - Rounds 4-5: fresh implementer, **one tier up**, told what was already tried.
     Deep escalates to Principal — that is what Principal is for, and a repeated
     failure at Deep is the signal it waits on. Already at Principal? Keep the
     tier and dispatch a fresh implementer with a clean context and an explicit
     account of what has been tried and ruled out — a fresh context is the
     variable you have left.
   - At the cap: adjudicate each open finding — park it with a written ruling,
     or STOP and report BLOCKED if it's load-bearing. Silent discards forbidden.
6. **Record & next** — append the round and completion lines to the ledger in
   the same message as your other bookkeeping, then move on. Don't pause to ask
   "should I continue?" — execute the plan.

Spawn independent sub-tasks in parallel when they touch disjoint files.

## Final Review

After all sub-tasks, including any from a property hunt: one whole-branch review on the **Deep** tier over
`$(git merge-base <base-branch> HEAD)..HEAD`, where `<base-branch>` is the branch
this work targets (usually `main`). Hand it the ledger path and `invariants.md` along with the diff,
have it confirm every confirmed invariant is enforced as `invariants.md` says, and tell it to triage the `minor (deferred)` and `parked` lines — which must be
fixed before merge, which stand. A roll-up nobody reads is a silent discard.

If it returns findings, dispatch **one** fix agent with the complete list — not
one fixer per finding — with the Iteration Loop's ownership and reading
contract. Its requirements are those findings, and its files are the files
they cite within the branch diff. Then one scoped re-review of that fix diff. Adjudicate
any residuals as above. Before deleting the run directory, make sure confirmed
invariants that exist nowhere else were kept (user) or returned in your final
report (subagent). Then delete `./agent-working/<task-slug>/`, and nothing else:
other runs and skills (a property hunt's fault reports and `properties.patch`, a threat
audit) keep artifacts there that may not have been adopted yet. Remove
`./agent-working/` itself only when it holds nothing but its `.gitignore`, which is
invisible to `git status` and would otherwise accumulate unnoticed.
