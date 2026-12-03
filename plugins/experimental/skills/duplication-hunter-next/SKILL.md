---
name: duplication-hunter-next
description: >
  Use when asked to find duplicated code or duplicated functionality in a PR, branch, commit range or
  whole project — copy-pasted lines, methods that do the same job, or a new library, package or
  subsystem that rebuilds a capability the repository already has — or to audit a codebase for
  consolidation opportunities. Read-only: reports ranked findings with a consolidation
  recommendation for each; never edits. Not for style, naming or single-function simplification.
---

<!--
  Original local addition (not ported from upstream). Parts of this skill are condensed copies of
  plugins/pr-review-toolkit/commands/pr-review-toolkit.md, which is the source of truth; update them
  together:
    - "Choose the model(s)"            <- step 4 (reviewer model selection)
    - the unrecognised-token rule      <- step 1
    - "Fan out" parallel safety         <- step 5
    - roll-call, dedupe, verification   <- steps 6-7
  The duplication is deliberate: the plugins share no include mechanism. On promotion into
  pr-review-toolkit, reference those steps instead of keeping a copy.
-->

> **Experimental.** New skill with no stable counterpart yet. It may change or disappear
> without notice.

# Duplication Hunter

Find duplication that a diff-only review misses: code a change introduces that the repository already
has, and capabilities provided more than once across a project. This skill orchestrates the read-only
`experimental:duplication-hunter` agent — one instance per area — then merges what the instances found,
because duplication between distant folders is invisible to any single instance.

**This skill never edits.** It has no fix phase. It reports; the user decides what to consolidate.

```
/duplication-hunter-next [paths... | <range> | pr:<n>] [model:<names>] [parallel] [max-shards:N]
```

## 1. Resolve the scope

- **Mode.** A commit range (`main...HEAD`, `abc123^..abc123`), a branch name, or `pr:<n>` selects **diff
  mode**. One or more paths, or no argument at all, select **project mode**.
- **Diff mode — normalise to an explicit range** before running any diff command:
  - A range is used as given.
  - A branch `<b>` becomes `<default>...<b>`, with `<default>` from
    `git symbolic-ref refs/remotes/origin/HEAD --short`. (`git diff <b>` alone compares against the working
    tree, so a checked-out branch would look empty.)
  - `pr:<n>`: resolve the repository `gh` targets once — `gh repo view --json nameWithOwner,url` — and use
    it for both the metadata and the fetch, since `origin` may be a fork. Read
    `gh pr view <n> -R <nameWithOwner> --json baseRefName,baseRefOid,headRefOid`, make both commits
    available with `git fetch <url> <baseRefName> pull/<n>/head` (fetching touches refs and objects, never
    the working tree), and use `<baseRefOid>...<headRefOid>`.

  Then resolve the changed files with `git diff -M --name-status <range>`. Rename detection keeps moves from
  looking like copies.
- **Source.** In diff mode the source is the range's head commit. Note whether the checkout matches it
  (`git rev-parse HEAD` equals it and `git status --porcelain` is empty). If not, **don't switch the
  user's checkout**: pass the head commit as `source:` and every dispatch reads through it
  (`git show`/`git grep <commit>`). In project mode the source is the working tree.
- Project mode: the scope is `git ls-files <paths>` (the whole repository if no paths), minus generated
  code, golden files and snapshots, vendored code, lock files and migrations. Run it from the repository
  root (`git rev-parse --show-toplevel`) after converting the caller's paths to root-relative ones —
  `git ls-files` run from a subdirectory lists only that subdirectory.
- **Empty scope — stop.** If a path matches no tracked files, or the range has an empty diff, say exactly
  that and stop. Never report an empty scope as clean.
- **Unrecognised token — stop and ask.** If any argument doesn't match the forms above (`max-shard:4`,
  `--parallel`, `models:opus`, a path that is really a typo), name it and ask. Don't guess.

State the resolved mode, range and source before dispatching anything.

## 2. Choose the model(s)

<!-- Condensed from /pr-review-toolkit step 4 (source of truth). Keep in sync. -->

Copilot CLI routes delegated subagents to the session model unless the dispatch names one, and it ignores
`model:` in agent frontmatter. Naming a model at dispatch time is the only thing that selects one.

| Alias | Family | Provider |
|-------|--------|----------|
| `opus` | latest Claude Opus | Anthropic (default) |
| `sonnet` | latest Claude Sonnet | Anthropic |
| `astra` | latest GPT Astra | OpenAI (default) |
| `sol` | latest GPT Sol | OpenAI |
| `mai` | latest MAI Code Flash | Microsoft |
| `gemini` | latest Gemini | Google (default) |

- Resolve each alias to the newest model in that family the host offers, and pass the concrete identifier
  as the **`model` argument of the subagent dispatch**. A model named in the prompt text does nothing.
- `model:<name>` runs every dispatch on that model; several names are assigned round-robin across shards.
- With no `model:`, pick the default alias for the session model's provider (`claude-*` → `opus`, `gpt-*` →
  `astra`, `mai-code-*` → `mai`, `gemini-*` → `gemini`) and ask **once**, before the first dispatch. If the
  session model matches none of these, offer the list with nothing preselected.
- An unknown alias: don't dispatch it; say which name you didn't recognise and ask.
- If the host has no per-dispatch model argument, say so and run on the session model rather than claiming
  a mixture.
- If a dispatch fails, report it, re-dispatch on a model that worked, and note the substitution.
- **Record the model each dispatch actually ran on** — the identifier, not the alias.

## 3. Shard

- **Project mode:** one shard per area — a project, package or top-level source folder. Group small areas
  together so no shard is trivially small. At most `max-shards` shards (default **8**); if there are more
  areas, group neighbours.
- **Diff mode:** measure with `git diff --shortstat <range>`. At or below **150 changed files and 20,000
  changed lines**, use a single shard covering the whole diff. Above either threshold, group the changed
  files by area (project, package or top-level folder) into at most `max-shards` shards (default **6** in
  diff mode).

Every shard searches the **whole repository** for equivalents; the area only limits what it inventories
and anchors findings on.

## 4. Fan out

Dispatch `experimental:duplication-hunter` once per shard, on the model chosen for it, with:

```
scope: <the resolved range, or the paths>
source: <the range's head commit | working tree>
mode: <diff | project>
area: <this shard's paths>            (omit for a single-shard run)
inventory: yes
```

With `parallel`, launch the shards simultaneously — always safe, since none of them edits and none
consumes another's output. Otherwise run them one at a time.

## 5. Merge across shards

Single-shard runs skip this step.

1. Collect every shard's `## Capability inventory`.
2. Group rows from **different** shards that describe the same capability — matching by plain-words name,
   shared key literals, similar entry-point names, or the same dependencies.
3. For each group not already covered by a finding, dispatch one targeted verification instance of
   `experimental:duplication-hunter`. Keep the run's original scope, source and mode — switching to project
   mode would admit pre-existing duplication and lose the range that tells whether documentation predates
   the change:

   ```
   scope: <the same resolved range or paths as the shards>
   source: <the same source as the shards>
   mode: <the same mode as the shards>
   focus: <the entry points of every row in the group>
   question: do these provide the same capability? Report it as a finding if so.
   ```

This step is what finds architectural duplication across distant folders, or across shards of one large
diff.

## 6. Consolidate and verify

<!-- Condensed from /pr-review-toolkit steps 6-7 (source of truth). Keep in sync. -->

- **Roll-call first.** One row per dispatch — every shard and every verification pass:

  ```markdown
  | Dispatch | Area | Model | Status |
  |---|---|---|---|
  | shard 1 | src/LibA, src/LibA.Tests | <model id> | returned |
  | verify: "seeded random primitives" | shard 2 × shard 4 | <model id> | returned |
  | shard 3 | tools/ | <model id> | FAILED — re-run on <model id> |
  ```

  A missing shard looks exactly like a clean area. The roll-call is what makes the difference visible.
- **Deduplicate.** Merge findings that name the same locations; keep the strongest evidence and list each
  dispatch that raised it.
- **Map severity by kind.** Duplication is never Critical.

  | Kind | Severity |
  |---|---|
  | `reuse` (line or method level, effort S/M) | **Important** |
  | `consolidation` (architectural, or effort L) | **Suggestion**, tagged `[needs design decision]` |
  | `intentional` | **Suggestion** |

- **Verify independently.** Read the cited lines of every finding — at minimum every cross-shard one and
  every single-dispatch one — from the same source the dispatches used (`git show <commit>:<path>` when the
  checkout doesn't match). Confirm the quoted evidence is really there and that the recommended direction
  doesn't break a cited layering rule. Mark each `[verified: what you checked]` or
  `[unverified: reason]`. Drop only findings you actively disconfirmed.

## 7. Report

```markdown
# Duplication Hunter Report

Mode: <diff | project> · Scope: <range or paths> · Source: <commit or working tree> · Shards: <n>

<roll-call table>

## Important (reuse)

### [LEVEL] <title> — confidence <N>, kind reuse, effort <S|M> [verified: ...]
- **Locations:** `path/a:12-48` (introduced) · `path/b:30-71` (existing)
- **Evidence:** `path/a:20`: `<quoted line>` — `path/b:41`: `<quoted line>`; <shared structure or call sequence>
- **Recommendation:** <one line: use the existing copy, and how>

## Suggestions (consolidation — needs design decision; intentional)

### [ARCHITECTURAL] <capability> — confidence <N>, kind <consolidation|intentional>, effort <S|M|L> [verified: ...]
- **Locations:** <every location, as above>
- **Evidence:** <the quoted evidence at every location, carried over from the dispatch>
- **Recommendation:** Canonical / Direction / Intent / Effort

## Suggested order of work
1. <cheapest high-value reuse first; consolidations that unblock others next>

## Layering rules found
- <rule> — <file:line>   (or: none — directions unchecked)

## Searched but clean
- <capabilities and items searched with no duplicate found>

## Not covered
- <areas or items no shard reached>

## Unverified
- <findings you could not confirm>
```

Within each severity, order findings architectural → method → line, then by confidence.

Print the report. If the user names an output file, write it **outside the repository** unless they
explicitly give a path inside it — a report file in the working tree is a mutation.
