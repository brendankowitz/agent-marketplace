# experimental

Staging area for in-development agents and skills. One plugin, not one per phase —
what lives here changes as work moves through it, and it is usually one or two things.

Install it alongside the stable plugins and compare directly:

```bash
copilot plugin install experimental@agent-marketplace
claude plugin install experimental@agent-marketplace
```

## Currently in flight

| Skill | Successor to | What is being tried |
|---|---|---|
| `duplication-hunter-next` | — (new) | Finds duplicated code and functionality at three levels: copy-pasted lines, methods that do the same job, and packages or subsystems that rebuild a capability the repository already has. Diff mode (a range, branch or `pr:<n>`) inventories what a change introduces and searches the whole repository for existing equivalents. Above 150 files or 20,000 lines it shards the diff by area. Project mode (paths) audits a codebase, one shard per area. Shards return capability inventories, which the skill merges to find duplication between distant folders, then verifies. Every finding quotes evidence at each location and recommends a canonical copy and a dependency direction, checked against the layering rules it finds in instruction files, ADRs and build manifests. Read-only, with no fix phase and no clone detector. Its worker is the read-only `experimental:duplication-hunter` agent (this plugin's `agents/`). Planned promotion target: `pr-review-toolkit`, as a seventh review agent plus a `/duplication-hunter` command. Design: [docs/superpowers/specs/2026-12-02-duplication-hunter-design.md](../../docs/superpowers/specs/2026-12-02-duplication-hunter-design.md). |
| `implement-task-next` | `build:implement-task` | A compaction-proof ledger under `./agent-working/`, a mixed-family Copilot recommended default (Luna / Sonnet / Opus / Astra) with Anthropic and GPT alternatives, a Luna reader on Copilot, per-tier reasoning effort, a bounded fix loop with tier escalation, an optional scoped `mutation-coverage-next` check for .NET tests, and a status contract for implementers. An invariant readiness gate runs before the first dispatch: it gathers invariants from the brief, ADR, investigations and instruction files, and judges whether they are behavioral, checkable, confirmed and consistent. If they fall short, a read-only analysis drafts proposals. Started by the user, it asks once to confirm. Started as a subagent, it stops with `NEEDS_CONTEXT invariants` for its dispatcher instead of confirming its own guesses. Implementers map each invariant to a test, preferring property tests where the rule quantifies over inputs, and reviewers return an invariant verdict. |
| `multi-agent-pr-next` | — (new) | A protocol for two or more agents fixing one issue on one PR through GitHub comments alone, with a kickoff prompt per agent. Pairs with `implement-task-next`. See its SKILL.md. |
| `multi-session-pr-next` | — (new) | A GitHub Copilot app parent turns an issue into acceptance checks, staffs local children (default limit four), routes independent reviews, and reports evidence at the published SHA. Kickoff names the delivery mode: `feature-pr` ends with one validated, review-ready feature PR for the human; `product-outcome` owns a bounded repository outcome and completes only after its PRs merge and integrated acceptance passes on the named target. Mode and authority are separate: `product-outcome` needs `ship` to merge; reviewer requests and archival remain separately granted. The parent offers the marketplace-first stack or named alternatives, then owns engineering decisions and escalates changes in scope, risk or authority. Unattended defaults are `feature-pr` and `hold`. Coordination stays in Copilot messages, not issue/PR comments. See the [skill](skills/multi-session-pr-next/SKILL.md), [parent protocol and recommended stack](skills/multi-session-pr-next/parent.md), and [kickoff prompts](skills/multi-session-pr-next/kickoff-prompt.md). Children load only `SKILL.md`; the parent also reads `parent.md`. The parent ranks work by critical path, records cross-owner contracts, and bounds any read-only helpers it uses. |
| `mutation-coverage-next` | — (new) | Stryker.NET mutation testing for "just enough" .NET tests: kill surviving mutants and identify redundant tests, with protected-test safeguards and a before/after lost-kill check. Requires the .NET SDK and PowerShell 7+. Used optionally by `implement-task-next`. See its SKILL.md for the workflow and limitations. |
| `property-hunt-next` | — (new) | Property-based correctness hunting, after Geoffrey Huntley's ["loops of agony"](https://ghuntley.com/agony/) and Alperen Keles's "Test, don't (just) verify". Invariants confirmed by a person become a property catalog, a hunter writes and runs property tests in a detached worktree, and a fresh verifier replays each counterexample from its seed. Verdicts are `confirmed`, `property_wrong`, `unreachable_input`, `flaky` or `needs_validation`. Confirmed faults are written one per file under `./agent-working/property-hunt/<run>/faults/`, shaped as `implement-task-next` task briefs, with the tests as `properties.patch`. It never fixes code or loosens a property. `standard` with `faults`, and `deep`, add deterministic in-process fault injection (`FakeTimeProvider`, Polly chaos strategies, fake handlers) and no container or OS chaos. Uses the repository's property-testing library and asks before adding one. .NET notes cover CsCheck, FsCheck and Hegel. Hegel's, Bombadil's and Antithesis's skills are optional and not vendored. |
| `threat-audit-next` | — (new) | Defensive, source-only vulnerability hunting, inspired by Cloudflare's security-audit skill. A finding must name the actor, boundary crossed and concrete result; `standard` and `deep` use a separate verifier when dispatch is available. In `quick`, the parent checks the hunter's candidates. Neither `quick` nor inline fallback at any level provides independent verification. Verdicts are `confirmed`, `needs_validation` or `rejected`; the report separates "examined, nothing found" from "not examined". Three levels: `quick` (one hunter, full evidence-bar and citation check), `standard` (mapper, hunter, fresh verifier) and `deep` (a hunter per attack surface, a gap critic and verification by candidate). Three further modes close the loop: `validate` triages an advisory against the exact source commit, `fix` proposes a mitigation or checks a patched worktree against every sibling path, and `learn` turns independently verified findings into rules that later hunts can discover. Runs are isolated and fail closed on missing or invalid agent outputs. It never runs target code or touches live systems, and findings stay under `./agent-working/`. Overlaps with `review:wa-security-review`, which is a best-practice checklist review rather than a vulnerability hunt. |
| `user-acceptance-test-next` | — (new) | A recorded UAT of a pull request: read the PR and linked issues or work items, confirm the acceptance criteria with the user (or propose them from the diff), run each one for real, and assemble a chaptered MP4 with PASS/FAIL per criterion showing HTTP exchanges, emitted logs, database rows, UI changes and doc changes, plus a written report. Command and API evidence is recorded in a notebook-style "workbench" page (cells run for real, results render as request/response, log, docs and browser cards); Playwright records browser evidence and the workbench, VHS tapes remain an alternative, and ffmpeg assembles. Optional narration through Azure AI Speech or the OS voice, and an optional background-music bed ducked under the voice. Node helpers run on Windows, macOS and Linux. Written for Copilot CLI and Claude Code. |

## Conventions

**Skills carry a `-next` suffix** in their frontmatter `name` and directory name
(`implement-task-next`). Skills appear to surface unnamespaced, so an unsuffixed
copy would collide with its stable counterpart. The suffix is what lets both be
installed at once and invoked side by side (`/implement-task` vs
`/implement-task-next`).

**Agents do not appear to need a suffix** — they surface namespaced by plugin
(`experimental:some-agent` vs `build:some-agent`), so a name clash should be
harmless.

> Both statements above are inferred from how skills and agents appear in host
> tool listings, not from platform documentation — unlike the `model:` behaviour
> in the root README, which is backed by observed CLI wire logs.
> Confirm before relying on them. If skills turn out to be plugin-namespaced,
> the `-next` suffix is unnecessary ceremony and promotion becomes a pure move.

**The plugin version stays `0.x`.** It signals unstable and is not a meaningful
changelog; the contents turn over too fast for the number to mean anything.

**Nothing here is supported.** Contents can change or disappear without notice.

## Promotion

Promotion **replaces** the skill it supersedes; the two do not coexist outside
this staging area. When an experiment is ready:

1. `git rm -r plugins/<target>/skills/<skill>` — delete the stable skill being
   superseded. Skip only if this is a brand-new skill with no stable counterpart.
2. `git mv plugins/experimental/skills/<skill>-next plugins/<target>/skills/<skill>`
   — move and rename the directory in one step, so it lands on the name just freed.
3. Drop the `-next` suffix from the frontmatter `name`.
4. Delete the `> **Experimental.**` callout at the top of the skill. Left in
   place, the promoted skill claims to be superseded by itself.
5. Bump the target plugin's version, **and update its `description`** if the
   skill list changed, in all four manifests:
   - `plugins/<target>/plugin.json`
   - `plugins/<target>/.claude-plugin/plugin.json`
   - `.github/plugin/marketplace.json`
   - `.claude-plugin/marketplace.json`
6. Remove the skill's row from the "Currently in flight" table above.
7. Search `plugins/` and `docs/` for `<skill>-next` and update references in other
   skills and docs to the promoted name.
8. Update the root `README.md` plugin table — both the target plugin's row and
   the `experimental` row, if either enumerates contents.

If an experiment is abandoned, delete it and remove its row from the table. An
entry that has sat here for more than a few weeks is either ready to promote or
ready to drop — leaving it makes this a graveyard rather than a staging area.
