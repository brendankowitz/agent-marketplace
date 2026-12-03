# Duplication hunter — design

Date: 2026-12-02. Status: **approved by the owner 2026-12-02** (with the builder-check answers below).
Staged in `plugins/experimental`; intended to be promoted into `plugins/pr-review-toolkit` later.

## Intent and why

Reviews in `/pr-review-toolkit` look only at the diff. None of its six reviewers asks "does this already exist in the
codebase?". The motivating case: in another repository, a large PR added a new pre-release library that rebuilt,
inside the diff, things an existing stable library in the same repository already had or should have had:
- a second fault-injection system, parallel to the existing library's edge-case injection;
- a second copy of the same national demographic reference data;
- its own deterministic primitives (seeded randomness, id derivation).

Eight reviewers on three models never flagged it, because each one judged the new code on its own merits.

The owner wants a "duplication hunter" reviewer that finds duplication at three levels (lines, methods,
architecture/capability) during reviews. It should also be callable separately to audit a whole project.

## Staging (owner's decision)

Build it in `plugins/experimental` first, and leave `pr-review-toolkit` untouched until promotion:
- **Agent:** `plugins/experimental/agents/duplication-hunter.md`, which surfaces as `experimental:duplication-hunter`.
  Agents need no `-next` suffix.
- **Skill:** `plugins/experimental/skills/duplication-hunter-next/SKILL.md`, invoked as `/duplication-hunter-next`. It
  takes the place of the `/duplication-audit` command from the first draft. Experimental ships skills, not commands, and its skills carry
  `-next`.
- **Platforms:** experimental ships for Copilot CLI and Claude Code, not Kimi. There is no upstream duplication
  reviewer on Claude Code, so the reason pr-review-toolkit skips Claude Code (two agents with the same name) does not
  apply here.
- **Licence:** BSD-3-Clause, like the rest of experimental. Both files are original, so no Anthropic attribution.

The promotion path is described under "Promotion" below.

## Goals

1. **A read-only agent with diff mode as the default.**
   - Findings are anchored on changed lines.
   - It searches the whole repository for anything the diff introduces that already exists, and also catches
     duplication inside the diff itself.
2. **Three levels of duplication:**
   - **Line:** copy-pasted or near-identical blocks.
   - **Method/function:** the same behaviour under different names or signatures.
   - **Architectural/capability:** two subsystems, packages, pipelines, registries, catalogs or primitive sets that
     do the same job.
3. **A `/duplication-hunter-next` skill that orchestrates the agent** in two modes:
   - **diff review** of a range, branch or PR, sharded when the diff is large;
   - **project-wide audit** of the repository or chosen paths, sharded by area.

   Both modes produce a consolidated, ranked report and are read-only.
4. **Every finding gives a consolidation recommendation:**
   - which copy should be canonical;
   - which direction the dependency should run;
   - whether the target repo's layering and package rules allow it. These rules can live in instruction files, ADRs
     or build files; an example is "a stable package must not depend on a pre-release one".

## Non-goals

- Applying fixes. Both the agent and the skill only report.
- Style or naming review (code-reviewer), simplification inside one function (code-simplifier), type design
  (type-design-analyzer).
- Changing `pr-review-toolkit` during the experiment.
- Kimi Code support while the work is experimental.

## Anti-goals (failure even if it "works")

- **Noise.** Flagging boilerplate that is supposed to look alike: DTOs/records, guard clauses, `using`/`try` scaffolding,
  test arrange blocks, generated code, golden files, vendored code, lock files, migrations.
- **Wrong-DRY recommendations.** Merging code that only looks alike but changes for different reasons. Proposing a
  shared abstraction that couples unrelated modules, or that breaks the repo's layering or package-stability rules.
- **Duplicate findings.** Re-reporting what code-simplifier (within-function clean-up), type-design-analyzer or
  code-reviewer own. If a finding overlaps with theirs, say so, as code-simplifier does with silent-failure-hunter.
- **Unverified claims.** Asserting similarity without quoting the evidence (shared literals, structure, call sequences)
  at every location.

## Constraints

- **Agent conventions:**
  - Frontmatter: `name: duplication-hunter`; `description` starts "Read-only reviewer — reports findings, never edits
    files."; `tools: Read, Grep, Glob, Bash` (B11).
  - Body has a "When to invoke" section and the uniform `## Output contract` used by pr-review-toolkit's agents
    (no edits, no working-tree mutation, scratch only outside the repository).
  - No `model:` field; the skill chooses the model at dispatch time.
- **Skill conventions:** frontmatter `name: duplication-hunter-next` and a `description`; the `> **Experimental.**`
  callout at the top; a row in the experimental README's "Currently in flight" table.
- **Version:** experimental `0.7.0` → `0.8.0` as planned; main reached `0.8.1` first, so it ships as
  `0.9.0`, with the description unchanged, in `plugins/experimental/plugin.json`,
  `plugins/experimental/.claude-plugin/plugin.json`, `.github/plugin/marketplace.json` and
  `.claude-plugin/marketplace.json`. Mention the new agent and skill in the root `README.md` experimental row.
- **No downloads:** no clone detector, no `npx` (B4).
- **Models:** the agent is model-agnostic. The skill uses pr-review-toolkit's `model:` aliases and its "record what
  actually ran" rules (B7).

## Approaches considered

- **A. One agent with two modes.**
  - **For:** cheapest; one file.
  - **Against:** a project-wide audit in one agent's context either samples a large repository or runs out of room,
    and misses duplication between distant folders.
- **B. The agent, plus an orchestrator that fans out per area and merges (chosen by the owner).**
  - **For:** the only option that scales to large repositories.
  - **Against:** more to build and maintain.
- **C. Just wrap a clone detector (e.g. jscpd).**
  - **For:** fast and precise for line-level copies.
  - **Against:** blind to method-level and architectural duplication, which is the case that motivated this.
  - **What it gives the design:** nothing. The owner dropped it (B4); line-level duplication is found by search.

## Design

### Agent: `duplication-hunter`

The name is the owner's choice. It pairs with `silent-failure-hunter`.

**Scope.** The default is local changes: staged, unstaged and untracked. The caller can instead name a PR, branch,
range or files. When the caller says project-wide, or names paths without a diff, it runs in project mode over those
paths. Every named scope is resolved to an explicit comparison (a branch becomes `<default>...<branch>`, a PR becomes
`<baseRefOid>...<headRefOid>`), and the agent reads the range's head commit — through `git show`/`git grep <commit>`
when the checkout differs — rather than whatever is checked out.

**Diff mode.**
1. **Inventory what the diff introduces:** new or changed types, public or exported functions and methods, new files,
   folders, projects or packages, new constants, catalogs and reference-data tables, and new pipelines or registries.
2. **Search the rest of the repository for each item.** Use:
   - name and synonym search;
   - signature shape;
   - distinctive literals (URLs, code systems, magic numbers, message strings);
   - distinctive call sequences;
   - for packages and folders, the capability they provide.
3. **Find within-diff duplication:** files that repeat each other inside the change.
4. **Line level by search:** grep distinctive added lines and literals across the repository. Use rename detection
   (`git diff -M`) so moved code is not reported as a copy of its old location.
5. **Prioritise on large diffs (B1):** inventory in this order — new projects, packages and folders; public or exported
   API; reference data, catalogs and constants; everything else. Stop when context runs short, and list what was not
   covered under "Not covered".

**Project mode.** The same three levels over the given paths. Report what it could not cover rather than implying
completeness.

**Area and inventory inputs.** A caller may limit the agent to an *area* (a subset of the changed or audited paths)
while it still searches the whole repository, and may ask for a **capability inventory**: one row per capability the
area provides — capability name, entry points (`file:line`), key literals, depends on. The skill merges these across
shards.

**Layering rules (B2).** Before recommending a direction, run a bounded search and record what was found.

**Levels and evidence.** Each finding names its level (line / method / architectural), lists every location
(`file:line` ranges), and quotes the evidence that makes them the same: shared literals, matching structure, same
inputs and outputs, same algorithm. Architectural findings name the capability, e.g. "deterministic RNG + id
derivation", "demographics reference data", "fault-injection pipeline".

**Consolidation recommendation.** Every finding covers four things:
- **Canonical location:** which copy should be canonical, and why (older, more complete, better tested, lower layer).
- **Direction:** where the shared code should live and which way the dependency should run, checked against the
  layering rules found. Where no valid direction exists, say so.
- **Intent check:** whether the duplication looks intentional (different reasons to change, a performance-specific
  copy, a test oracle). If so, report it as "intentional, document why" rather than "merge".
- **Effort:** a rough size, S/M/L.

**Kind.** Every finding is tagged with exactly one kind, which drives severity (B3):
- `reuse` — the diff adds something that already exists; the new code can use the existing copy (S/M effort).
- `consolidation` — two copies should be merged, or the effort is L, or the level is architectural.
- `intentional` — looks deliberate; document why.

**A change cannot exempt itself.** Duplication is `intentional` when the code itself shows the reason (a test oracle,
a performance-specific copy, different reasons to change), or when documentation that predates the change, or a
source-of-truth comment on the copy itself, states it. An ADR or README added by the change that only asserts "we
chose to rebuild X" is the decision the review exists to surface. Unless the code independently shows the reason, it
is reported as `consolidation`, with the rationale quoted. Capabilities
are compared by the job they do, not by mechanism or completeness. A less complete existing copy becomes a
canonical-location question ("move the richer content down"), not a reason to dismiss. (Added after acceptance;
see "Acceptance results".)

**Confidence and filtering.**
- Scores run 0–100, and only findings ≥ 80 are reported, aligned with code-reviewer's bands.
- Built-in exclusions: generated code, goldens and snapshots, vendored code, lock files, migrations, and boilerplate
  shapes.
- Tests are reviewed but rated lower unless they duplicate production logic or test helpers.

**Output.** Findings are grouped by level, then ranked. After them come these sections:
- "Layering rules found": each rule and its source file, or "none — direction unchecked";
- "Searched but clean", so the caller can tell coverage from absence;
- "Not covered";
- the capability inventory, when asked for.

The Output contract governs all of it.

### Skill: `/duplication-hunter-next`

`/duplication-hunter-next [paths... | <range> | pr:<n>] [model:<names>] [parallel] [max-shards:N]`. Read-only; no fix
phase.

1. **Scope.**
   - **Mode.** A range, branch or `pr:<n>` selects diff mode. Paths, or no argument, select project mode over the
     repository's tracked source (`git ls-files`) minus the exclusions.
   - **Range and source.** Branch and PR inputs are normalised to an explicit range (PR commits are fetched, which
     never touches the working tree). The range's head commit is the source every dispatch reads; the user's
     checkout is never switched.
   - **Empty scope.** If a named path matches no tracked files, or a range has an empty diff, say so and stop. Never
     report an empty scope as clean.
   - **Unrecognised tokens.** Stop and ask; don't guess.
2. **Shard.**
   - **Project mode:** one shard per area (project, package or top-level source folder), grouping small areas, up to
     `max-shards` (default 8).
   - **Diff mode:** one agent covers the whole diff unless it exceeds 150 changed files or 20,000 changed lines
     (`git diff --shortstat`). Above that, shard the changed files by area, up to `max-shards` (default 6 in diff
     mode).
3. **Fan out.** Dispatch `experimental:duplication-hunter` per shard with the mode, area and `inventory: yes`.
4. **Merge across shards.** Group capability inventories by name and evidence to find capabilities provided more than
   once. Then dispatch one targeted verification pass per candidate group, keeping the run's scope, source and mode
   and narrowing it with `focus:` to the group's entry points. This is where architectural duplication
   across distant folders, or across shards of one diff, is found.
5. **Consolidate and verify.**
   - Deduplicate the findings.
   - Map severity by kind (B3).
   - Spot-check every cross-shard finding against the code, and mark each one `[verified]` or
     `[unverified: reason]`.
   - Open with a roll-call: one row per shard or verification dispatch, the model that actually ran, and its status.
6. **Report.**
   - **Order:** architectural findings first, then method, then line.
   - **Contents:** each finding carries its consolidation recommendation. Then come a suggested order of work,
     "Searched but clean", "Not covered" and "Unverified".
   - **Output file:** the skill prints the report. If the caller names a file, write it outside the repository
     unless the caller explicitly gives a path inside it.

### Promotion (later, not in this change)

When the experiment proves out, follow the experimental README's promotion steps, adapted for a non-skill target:
- **Move the agent:** `git mv` it to `plugins/pr-review-toolkit/agents/duplication-hunter.agent.md`. Switch to
  `tools: ["read", "search", "execute"]` to match that plugin's dialect.
- **Convert the skill:** turn it into `plugins/pr-review-toolkit/commands/duplication-hunter.md` (`/duplication-hunter`). pr-review-toolkit
  ships commands, and Kimi only picks up that plugin's commands.
- **Wire it into `/pr-review-toolkit`:**
  - add it as the seventh agent, with a `duplication` aspect and "all" running seven;
  - shard on large diffs as the skill does;
  - map severity per B3, and have the fix phase apply `[needs design decision]` findings only when the user names
    them;
  - add conflict lines for code-simplifier and code-reviewer overlaps (B6).
- **Update the version and counts:** bump to 1.2.0, and change "six" to "seven" in its manifests and the READMEs.
  The new files are local additions, not ports.

## Left to the builder

Exact prompt wording:
- thresholds (minimum duplicated-block size, similarity cut-offs);
- shard-sizing heuristics;
- the exact capability-inventory table layout.

## Builder check

These are questions a builder would otherwise have to guess, ranked by how much a wrong guess would cost.
**[owner: decided]** marks the owner's answers; **[builder's call]** marks ones settled by the builder, which the
owner may overrule.

- **B1. Very large diffs. [owner: decided]**
  - **The problem:** the motivating PR is about 500 files and 70,000 lines. One agent hits the same context limit
    that ruled out option A.
  - **Decision:** the agent always prioritises and reports what it skipped, and above a threshold the orchestrator
    shards the diff by area and merges.
  - **Builder's calls:** the threshold is 150 files or 20,000 lines, with at most 6 shards. The orchestrator is
    `/duplication-hunter-next` while the work is experimental, and acceptance check 1 is judged on its sharded run.
- **B2. Where layering rules live. [builder's call]**
  - **The problem:** rules like "stable must not depend on pre-release" are often not in instruction files. In the
    motivating case only a build-props comment and an ADR held it.
  - **The search:**
    - instruction files: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`;
    - ADR folders (`**/adr/**`, `**/decisions/**`), grepped for dependency, layering, stability, package and
      pre-release terms;
    - build and package manifests (`Directory.Build.props`, `Directory.Packages.props`, `*.csproj`, `package.json`,
      `pyproject.toml`, `Cargo.toml`), checked for version suffixes and pre-release markers.
  - **Budget:** grep first, then read at most about ten matching files.
  - **Result:** record each rule and its source. If none is found, say the direction is unchecked.
- **B3. Severity. [owner: decided]**
  - Never Critical.
  - Kind `reuse` (line or method level, effort S/M) → Important.
  - Kinds `consolidation` (architectural, or effort L) and `intentional` → Suggestion.
  - `consolidation` findings are tagged `[needs design decision]`. The skill has no fix phase. After promotion,
    `/pr-review-toolkit` applies them only when the user names them individually.
- **B4. Clone detector. [owner: decided]** None. `npx jscpd` would download an unpinned package and can hang on an
  install prompt. Line-level duplication is found by search.
- **B5. Public-repo hygiene. [builder's call]**
  - **The rule:** docs, prompts and examples describe the motivating case generically.
  - **What stays out:** no code, file paths, project names or dataset names from the motivating repository.
  - **Where specifics live:** the concrete acceptance commands stay in the session plan, not this file.
- **B6. Overlap with code-reviewer and code-simplifier. [builder's call]** The agent states any overlap in the
  finding. It does not assert what the other agents concluded, because it never sees their output. Merging
  overlapping findings is for `/pr-review-toolkit` after promotion.
- **B7. Copied orchestration text in the skill. [builder's call]**
  - **What to copy:** condensed copies of `/pr-review-toolkit` step 4 (the alias table, passing the model as the
    dispatch argument, recording what ran, asking once, and handling a failed dispatch), the step 1
    unrecognised-token rule, the step 5 parallel-safety note, and the steps 6–7 roll-call, deduplication and
    verification rules.
  - **Marking the copy:** an HTML comment lists each copied part and the step that is its source of truth. Section
    comments repeat the marker. (The self-review run found the first draft marked only step 4.)
  - **On Claude Code:** if the host cannot select a model per dispatch, say so and run on the session model.
- **B8. Naming. [owner: decided]** The agent is `duplication-hunter` and the skill is `duplication-hunter-next`
  (`/duplication-hunter-next`), covering both modes. Agents are plugin-namespaced and skills are not, so the shared
  stem does not collide. After promotion the `-next` suffix is dropped.
- **B9. Agent discovery. [answered by the repo]** Phase plugins already ship `agents/<name>.md` with no `agents` key in
  `plugin.json`. Both hosts discover the directory by default, so no manifest key is added. `plugins/experimental/agents/`
  currently holds only `.gitkeep`, so this is experimental's first agent. Task-level verification confirms it surfaces.
- **B10. File name. [builder's call]** `duplication-hunter.md`, following the phase-plugin convention. Promotion
  renames it to `.agent.md`.
- **B11. Tool allowlist. [builder's call]**
  - **Portable form:** `tools: Read, Grep, Glob, Bash`.
  - **Copilot:** its custom-agent reference accepts a comma-separated string. Aliases are case-insensitive (`Read` →
    read, `Grep`/`Glob` → search, `Bash` → execute), and unknown names are ignored.
  - **Claude Code:** uses these names natively.
  - **Net effect:** the agent has no edit tool on either host. This departs from the portable "name + description
    only" convention, because the read-only guarantee is worth it.

## Acceptance checks (manual; the repo has no test harness for prompts)

1. **The motivating case.** `/duplication-hunter-next <range of the motivating PR>` reports, at ≥ 80 confidence, at
   least the duplicated fault-injection capability and the duplicated demographics reference data. Each comes with a
   consolidation recommendation that respects the repository's stable/pre-release package rule.
2. **Project-wide audit.** `/duplication-hunter-next <core source folder>` on the same repository completes with:
   - a roll-call;
   - ranked findings;
   - a "searched but clean" list.

   It must not flag goldens, generated code or plain DTO boilerplate.
3. **Clean on a small diff.** Running the agent on a small, clean diff reports nothing (no noise).
4. **Manifests consistent.** Experimental is 0.8.0 in all four manifests, and every JSON manifest still parses.
   `pr-review-toolkit` is unchanged.

## Acceptance results (2026-12-02)

The runs were simulated by dispatching subagents that follow the agent prompt, with this session acting as the
skill's orchestrator. All runs used one model. The target repository was only read.

- **Check 1 — the motivating case: PASS after one prompt revision.**
  - **Run 1:** the PR was split into six shards, and the shards found both target duplications. They then dismissed
    both, for three reasons:
    - the PR's own new ADR and doc page described the rebuild as deliberate;
    - the mechanisms differed;
    - the existing copy was less complete.
  - **Fix:** the self-exemption and capability rules described under "Kind".
  - **Re-run:** both targets were reported at confidence 80 as `consolidation`. Each came with a direction that obeys
    the repository's stable/pre-release rule, which the agent found in a build-props comment and an ADR, not in
    instruction files (B2).
  - **Margin:** both scores sit exactly on the threshold.
- **Check 2 — project audit of a large core folder: PASS.**
  - The audit used eight shards, and every shard returned the roll-call inputs, findings, "Searched but clean", "Not
    covered" and an inventory.
  - Generated model files were excluded. No golden, DTO or boilerplate findings were reported.
  - Several capabilities, such as reference parsing and primitive-type catalogs, were found independently by two or
    three shards.
  - The merge step's targeted verification dispatch went unexercised, because every candidate group was already a
    finding.
- **Check 3 — a clean small diff: borderline after the revision.**
  - Before the revision, a small prompt-only commit produced no findings. Afterwards it produced one finding at
    exactly 80: a documentation rule restated in a second plugin, which had already drifted. The finding has evidence
    and arguably earns its place, but sensitivity went up.
- **Rename-only diff and self-review: PASS.** Moves were not reported as copies. Copies with a source-of-truth comment
  on them were not flagged. The first self-review found copied orchestration text without such a comment, which was
  then fixed.
- **Discovery:** `copilot --plugin-dir plugins/experimental` lists `experimental:duplication-hunter` and
  `duplication-hunter-next`.

**Open gaps:**
- **Not yet tested:** a real installed `/duplication-hunter-next` run, Claude Code, the empty-scope and near-miss
  token stops, and a mixed-model run.
- **Threshold:** both target findings are borderline at 80.
- **Report length:** a large audit returns about 55 findings, so a `top:N` or consolidations-only view may be worth
  adding.
- **Generated code:** the generator rule was clarified after check 2. It reports duplicate generators, anchored on
  the generator sources, never on the generated output.
