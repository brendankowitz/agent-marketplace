---
name: mutation-coverage-next
description: Use Stryker.NET mutation testing (optionally Mutato for faster gap-finding) to curate a .NET (C#) test suite to "just enough" coverage - close surviving-mutant gaps, document equivalent mutants, and prune tests that kill no mutants or only duplicate other tests' kills. Read-only toward repository configuration by default. Use when asked to run Stryker, Mutato or mutation testing, improve a mutation score, investigate surviving mutants, or check whether a .NET test suite has redundant tests. Not for plain line-coverage requests or non-.NET projects.
---

> **Experimental.** New in the `experimental` plugin; it may change or disappear without
> notice. There is no stable counterpart yet.

# Mutation Coverage

Mutation testing changes production code one small edit at a time (a "mutant") and runs the
tests. A mutant the tests catch is **killed**; one they miss **survived**. Survivors point at
missing assertions or branches. Tests that kill nothing, or whose kills another test already
covers, add runtime without adding protection.

The goal is **just enough** tests: every behaviorally meaningful mutant killed, with as few
overlapping tests as possible. Mutation score is a means, not the target.

**Prerequisites:** the .NET SDK (.NET 10+ for `dnx` and for Mutato), PowerShell 7+ (`pwsh`; the
scripts do not run on Windows PowerShell 5.1), and git if you use `--since`.

**Script paths.** `scripts/...` below is relative to this skill's directory. Step 2 changes
directory into the test project, so resolve this skill's absolute directory once and call the
scripts as `pwsh <skill-dir>/scripts/...`.

**Script exit codes.** `Get-MutationSummary.ps1` exits 0 (summary printed), 1 (kills lost versus
the baseline: a verdict), or 2 (the report is missing, empty, malformed or unusable: **not** a
verdict; read the message, fix the run, and try again). A section marked `UNAVAILABLE` means the
data cannot support it; do not act on it.

**No repository configuration changes by default.** Do not create or edit
`.config/dotnet-tools.json`, `.gitignore`, agent instructions (`AGENTS.md`, `CLAUDE.md`,
`.github/copilot-instructions.md`), `CONTRIBUTING.md`, project files, `stryker-config.json` or
`.mutato/` unless the user asks for repository setup (see "Optional: set the repository up").
Tests you add or prune, and Stryker disable comments (section 4), are the work itself, not
configuration. Write every report and log to an output directory **outside the repository** and
unique to this session, `<out>` below. Create it once, note the resolved path, and reuse it for
every run in the session, for example
`Join-Path ([IO.Path]::GetTempPath()) "mutation-<repo name>-$([guid]::NewGuid().ToString('N').Substring(0, 8))"`.
A shared path would let a parallel session or another worktree overwrite your reports.

## Engines

| | Stryker.NET (default) | Mutato (optional) |
|---|---|---|
| Use for | Everything, including pruning (section 5) | Finding and closing gaps (sections 3-4) and the lost-kill check (section 6) |
| Kill matrix | Every killing test with `--disable-bail` | **One killer per mutant**; it has no `--disable-bail`, so pruning is impossible |
| Speed | Full-project runs can take tens of minutes | One instrumented build, warm in-process hosts, run history in the user's cache; typically several times faster |
| Limits | Its MTP runner (`--test-runner mtp`) is a preview | Preview; test project must target .NET (Core), not only .NET Framework; ignores `// Stryker disable` comments |
| Report | `reports/mutation-report.json` | `--json <file>` in the same Stryker schema |

Use Mutato only when the user asks for it, the repository already uses it (`.mutato/` or
`dotnet-mutato` in the tool manifest), or the user agrees after you suggest it for a slow
gap-closing loop. `Get-MutationSummary.ps1` reads either engine's report, but **never compare a
report from one engine against a baseline from the other**: their mutants and mutator names
differ, so the lost-kill check would be meaningless. Run pruning, and the proof run after it, on
Stryker.

## 0. Check the repository (read-only)

Before the first run, check each item without changing anything:

| Check | Where to look | If missing |
|---|---|---|
| Tool | `.config/dotnet-tools.json` lists `dotnet-stryker` (or `dotnet-mutato`) | Run it unpinned (below); do not install it into the repo |
| Profile present | `## Mutation Testing` section in the agent instructions | Build it for this session (P1-P4) |
| Profile current | Every `-p` target and test project it names still exists | Use corrected values for this run and tell the user which entries are stale |

**Tool command.** `<stryker>` below means `dotnet stryker` (after a `dotnet tool restore`, which
changes no files) when the manifest pins it, otherwise `dnx --yes dotnet-stryker@<version>`. On a
pre-.NET 10 SDK without `dnx`, install it outside the repository with
`dotnet tool install dotnet-stryker --version <version> --tool-path <out>/tools` and call
`<out>/tools/dotnet-stryker`, or ask before installing it globally. `<mutato>` is likewise
`dotnet mutato` when pinned, else `dnx --yes dotnet-mutato@<version>`. Choose `<version>` once
per session (`dotnet package search <package> --exact-match` lists them; the latest is fine) and
keep it, so before and after reports come from the same tool version. Name the engine and
version in the final report.

With the tool command and a profile (saved or session-only) in hand, continue at section 1
(Choose the smallest scope).

### Load or build the repository profile

Repository-specific facts live in the repository's agent instructions, not in this skill. Look
for a `## Mutation Testing` section in `AGENTS.md` (or, if the repository has no `AGENTS.md`, in
`CLAUDE.md` or `.github/copilot-instructions.md`). If it exists, use it. If it does not, work it
out for this session and keep it in the conversation (or the session's working folder), not in
the repository:

- **P1. Find targets.** Run `pwsh <skill-dir>/scripts/Get-MutationTargets.ps1 -Root <repo root> | Format-List`.
  It lists each test project with a suggested production project (`Target`), how it was chosen
  (`Match`), and all `Candidates`. Only `exact` is trustworthy; confirm `sole-reference`,
  `prefix` and `none` by reading the test code. It can miss projects that get their test
  settings only from `Directory.Build.props`, and it warns about projects named like tests that
  it skipped; add those by hand. Mark projects that are E2E, integration, container, or network
  dependent as excluded.
- **P2. Find conventions.** Read existing agent instructions, `CONTRIBUTING.md`, and a few test
  files to learn the test framework, assertion and mocking libraries, naming and structure
  conventions, and setup steps (submodules, fixtures, services).
- **P3. Find protected tests.** Search for tests that must survive regardless of kill data:
  regression tests (names or comments citing issues/bugs), version- or platform-specific
  variants, tests that enumerate types or fixtures and fail when a new one is unclassified
  (reflection scans, "every corpus row must compile" checks), architecture/guard tests, and
  security or multi-tenant boundary tests. Record them by name or pattern.
- **P4. Show the profile** to the user using the template below, so they can correct it, and use
  it for this session. Keep it short; it is read on every run. When another skill runs this one
  for a scoped check with no user to confirm (for example `implement-task-next`), limit P1 to the
  projects the change touches, skip P3 (a scoped run never prunes), follow the caller's
  constraints, put the inferred profile in your report instead, and continue.

```markdown
## Mutation Testing

Use the mutation-coverage skill (published as `mutation-coverage-next` while experimental) if it
is installed; otherwise follow this section by hand. Run Stryker from the test project directory
with `<stryker> -p <Target> -r json -r html -r dots --disable-bail -O <output dir outside the repository>`,
where `<stryker>` is `dotnet stryker` if the tool manifest pins it, else
`dnx --yes dotnet-stryker@<version>` with one version for both runs of a comparison.

| Test project | `-p` target | Notes |
|---|---|---|
| `tests/Foo.Tests` | `Foo.csproj` | |
| `tests/Foo.E2E.Tests` | excluded | needs a running server |

- Setup: <steps such as `git submodule update --init --recursive`, or "none">.
- Test conventions: <framework, assertion/mocking libraries, naming pattern>.
- Never remove: <protected tests by name or pattern, with one-line reasons>.
```

When later runs teach something durable (a new exclusion, a slow project, a protected test),
note it in your final report and offer to update the profile; do not edit this skill.

### Optional: set the repository up

Only when the user asks (or accepts your offer at the end of a run), make whichever of these
they choose. Each is independent:

- Save the profile above as a `## Mutation Testing` section in the agent instructions.
- Pin the tool: `dotnet new tool-manifest` (if there is none) and
  `dotnet tool install dotnet-stryker` (or `dotnet-mutato`).
- Add `StrykerOutput/` to `.gitignore`, if the team wants in-repo output.
- Add a short `CONTRIBUTING.md` note on `dotnet tool restore` and a manual `dotnet stryker`
  example.
- For Mutato, `<mutato> init` (creates `.mutato/` with a config and its own `.gitignore`;
  `--hooks` also adds the `Mutato.Testing` package to test projects).

## 1. Choose the smallest scope

Full-project runs can take tens of minutes. Always scope unless the user asked for a
whole-project cleanup. Pruning needs a separate whole-project run (section 5).

| Situation | Stryker scope flags |
|---|---|
| Code changed on this branch | `--since:origin/<base branch>` (a fresh clone or CI checkout may have no local base branch) |
| Specific files | `-m "**/Path/File.cs"` (repeatable) |
| Specific spans | `-m "**/File.cs{start..end}"`; `start` and `end` are **character offsets** into the file, not line numbers |
| Whole-project curation | no filter |

If several test projects exercise one production project, per-test-project runs hide
redundancy between them. Stryker needs a run from the production project directory with each
test project passed as `-tp <path>` (repeatable) for that; say so to the user rather than
guessing.

Mutato's scope flags differ: `--since <ref>` (changed **lines** against `merge-base(<ref>, HEAD)`,
uncommitted changes included), `--files "<glob>"` (repeatable or comma-separated), and
`--filter <type or namespace prefix>`. It has no character-span scope. It also reads
`.mutato/config.json` when the repository has one, and a flag overrides only the key of the same
name: read the file first, and count any `since`, `files`, `filter` or `exclude-files` key in it
as part of the run's scope.

## 2. Run Stryker with the full kill matrix

```powershell
cd <test project directory>
Remove-Item -Recurse -Force <out>/<label>-before -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force <out> | Out-Null
<stryker> -p <Target> -r json -r html -r dots --disable-bail <scope flags> -O <out>/<label>-before *>&1 | Tee-Object <out>/<label>-before.log
"exit code: $LASTEXITCODE"
```

- Run each block in one PowerShell session and judge the run by the printed exit code, not by
  the shell's own status: a `pwsh -Command` wrapper does not pass the tool's exit code through.
- Clear the output directory first and check the run finished: if Stryker fails (red initial
  tests, wrong `-p`, bad `--since` base), an old report may still be sitting there. Stop if
  `reports/mutation-report.json` is missing or the exit code is non-zero. The summary prints the
  report's write time; make sure it is from this run.
- `-p` is the production project **file name** (not a path) from the profile.
- `-r json` is required; the summary script reads `reports/mutation-report.json`.
- `--disable-bail` is required: without it Stryker records only the first test that kills each
  mutant, which makes redundancy analysis meaningless.
- Keep the log. Search it for `safe mode` before trusting a clean result (see Troubleshooting).

### Mutato variant (gap-finding only)

```powershell
cd <repo root>
Remove-Item -Recurse -Force <out>/<label>-before -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force <out> | Out-Null
<mutato> --project <production .csproj path> --test-project <test .csproj path> <scope flags> --plain --no-history `
    --json <out>/<label>-before/reports/mutation-report.json --html <out>/<label>-before/reports/mutation-report.html `
    *>&1 | Tee-Object <out>/<label>-before.log
"exit code: $LASTEXITCODE"
```

- Always pass `--json` and `--html` (or `--no-html`): the default HTML path is `.mutato/reports/`
  inside the repository. `--project` and `--test-project` take paths, not file names.
- Exit 0 is a completed run with any score, and exit 2 a completed run whose score is below a
  break threshold the repository configured; both write a valid report. Exit 1 means no
  trustworthy result and no report (red baseline, build failure, bad flag): stop and fix it.
- `--no-history` makes every verdict observed in this run, which a before/after comparison
  (section 6) needs on both runs. Without it Mutato reuses steady verdicts from a run history in
  the user's cache (outside the repository); that is fine for a quick exploratory run.
- Mutato reports a survivor in first-touch code (a static initializer or one-time setup) that it
  could not confirm as `Ignored` with the reason `unverified: Survived`. The summary lists these
  separately; treat them as possible gaps. If the report has no scored mutants at all, it still
  lists them, then prints no score and exits 2.
- Its detached-run commands (`--detach`, `status`, `survivors`, `mutant`, `recheck`) and its
  `mcp` server keep run state under `.mutato/runs/` in the current directory. Use them only when
  the repository already has a `.mutato/` folder or the user agrees.

## 3. Summarize the report

```powershell
pwsh <skill-dir>/scripts/Get-MutationSummary.ps1 -ReportPath <out>/<label>-before/reports/mutation-report.json
```

The summary prints status counts and the score (killed / tested; `Timeout` counts as killed;
`Ignored`, `CompileError`, `RuntimeError` and `Pending` are excluded), then each **Survived** and
**NoCoverage** mutant with its source line, then any **unverified survivors** (Mutato only), then
**tests that killed no mutants**, then **tests whose kills are all covered by another test**. It marks Stryker `-m` and `--since` runs `PARTIAL`
(it cannot detect a scoped Mutato run), and withholds the two test sections (`UNAVAILABLE`) when
the run was partial, when no test names are in the report, or when the kill data looks like it
came from a bail-mode run, which is always the case for Mutato.

## 4. Close the gaps

For each survivor or uncovered mutant, decide which it is:

- **Missing behavior check**: add or strengthen a test that would fail with the mutation.
  Prefer extending an existing test's data rows or assertions over adding a new test. Follow
  the profile's test conventions and assert on public behavior, not on the mutated line.
- **Equivalent mutant**: the mutation cannot change observable behavior (an unreachable
  boundary, a log or exception message string, a branch already guaranteed by types). Do not
  write a test for it. Record why with a Stryker comment so later runs skip it:

  ```csharp
  // Stryker disable once Equality : value is clamped to [0, 28] by the only caller
  ```

  Every such comment hides a survivor from the next report, so list each one with its reason in
  the final report, and ask the user before adding more than a handful. Mutato does not read
  these comments, and its mutator names differ from Stryker's (Mutato's `Comparison` is a Stryker
  `Equality` mutant, for example). When the survivor came from a Mutato report, list it as
  equivalent in your report instead of adding a comment no Stryker run has checked.
- **Dead code**: if no caller can reach the branch, tell the user; removing production code is
  outside this skill unless they ask.

Never add a test whose only purpose is to execute a line without asserting a result.

## 5. Prune redundant tests

Pruning needs a Stryker report run with `--disable-bail`. A Mutato report records one killer per
mutant, so its redundancy sections are always `UNAVAILABLE`; do a Stryker whole-project run
first.

Removal candidates come from the summary's last two sections. If the run was `PARTIAL`, they
are `UNAVAILABLE`: do a whole-project run first (with its own `-before` directory), or stop and
tell the user pruning is not possible from this run. Before removing anything:

- **Only trust whole-scope results.** A test that kills nothing in a `-m` or `--since` run may
  kill mutants elsewhere. Confirm with a run whose scope covers everything the test exercises,
  normally the whole target project.
- **Check what the test is for.** Stryker mutates one production project. A test aimed at a
  different project, a test helper, fixture integrity, or round-trips against vendored data
  will show zero kills and may still be essential.
- **Parameterized tests are judged per method.** Depending on the runner, Stryker reports a
  `[Theory]` (or NUnit `[TestCase]` set) as one test or as one test per data row. The summary
  script merges rows into their method, so redundancy between rows is invisible; prune rows
  only by reasoning about the inputs, and remove whole methods only when the script flags them.
- **Identical tests are listed once.** When two tests kill exactly the same mutants, only the
  one sorting later is flagged as covered by the other. Do not remove the covering test too.
- **Prefer merging over deleting.** Fold a redundant test's unique assertions into the test that
  covers it, then remove it.
- **Respect the profile's never-remove list**, and by default never remove regression,
  version-specific, tripwire/census, architecture-guard, or security/tenancy tests.

Unless the user explicitly asked for a cleanup pass, list removal candidates with your reasoning
and let them decide instead of deleting.

## 6. Prove nothing was lost

After pruning or closing gaps, re-run the **same scope with the same engine** and compare
against the before report:

```powershell
Remove-Item -Recurse -Force <out>/<label>-after -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Force <out> | Out-Null
<stryker> -p <Target> -r json -r html -r dots --disable-bail <same scope flags> -O <out>/<label>-after *>&1 | Tee-Object <out>/<label>-after.log
"exit code: $LASTEXITCODE"
pwsh <skill-dir>/scripts/Get-MutationSummary.ps1 `
    -ReportPath <out>/<label>-after/reports/mutation-report.json `
    -BaselinePath <out>/<label>-before/reports/mutation-report.json
"summary exit code: $LASTEXITCODE"
```

For Mutato, run its variant from section 2 into `<out>/<label>-after` with the same flags, then
run the same summary command.

Exit 1 lists every mutant the baseline killed that is no longer killed, with its baseline and
current status. Restore or rewrite tests until that list is empty. An entry that was `Timeout`,
or sits on a loop condition, can be noise: re-run the after pass once before restoring tests.
Exit 2 is an unusable report or baseline, not a pass; "None." appears only on exit 0. One exit 2
needs no action: a baseline that killed nothing ("Baseline has no killed mutants") has no kills
to lose, so skip the comparison.

The comparison matches mutants by file, line, column, and mutation, so **production source must
be identical between the two runs**. Keep every compared pass (pruning or gap-closing) to
test-only changes. A disable comment or production edit shifts lines, so make it in a separate
pass with its own baseline.

## 7. Finish

- Run the touched test project's tests; they must pass.
- Report to the user: engine and version, scope, before/after mutation score, tests added, tests
  removed or merged (each with the covering test), equivalent mutants recorded (each with its
  reason), and anything unresolved, including methods Stryker rolled back in safe mode and
  Mutato's unverified survivors. Say where the reports are (`<out>`).
- Check `git status`, and from the repository root
  `git status --short --ignored -- ':(glob)**/.mutato/**' ':(glob)**/StrykerOutput/**'` for
  output in ignored folders: apart from tests and disable comments, the repository should be as
  you found it unless the user asked for setup. Offer the profile and any setup from "Optional:
  set the repository up" that would have saved time; do not apply it unasked.
- Do not commit unless the user asked you to.

## Troubleshooting

- **Many `CompileError` mutants**: expected for some code shapes; they do not affect the score.
  But when the run log reports a method rolled back in **safe mode** (for example CS0165 on
  pattern variables), Stryker drops every mutant in that method, so gaps there are invisible and
  the survivor list looks cleaner than it is. Search the log from step 2 for `safe mode` and
  list those methods to the user as untested by mutation rather than treating them as covered.
- **`Timeout` mutants**: usually mutated loop conditions; they count as killed. Timeout counts
  can vary slightly between runs.
- **Static initializers**: with the default `perTest` coverage, mutants in static constructors
  run against all tests. If kill data there looks wrong, re-run with a config file setting
  `coverage-analysis` to `perTestInIsolation`. In `stryker-config.json` the key sits inside the
  `"stryker-config"` object. Stryker reads only one config file, so copy the run directory's
  `stryker-config.json` (if it has one) to `<out>`, add the key there, and pass the copy with
  `-f <path>` to both the before and after runs, since it changes every result. Mutato handles
  first-touch code with a second unmutated pass and cold runs. That pass is on by default but
  stands down when the coverage pass takes over 60 seconds; pass `--recheck` for such suites, or
  their first-touch mutants read as false survivors.
- **Microsoft Testing Platform (Stryker)**: pass `--test-runner mtp` only for projects that actually run
  on MTP (MSTest.Sdk, TUnit, xUnit v3 without the VSTest adapter); it is a preview runner, and
  xUnit v3 can still run under VSTest. Some options, such as `--test-case-filter`, are not
  available with the xUnit v3 and TUnit MTP runners.
- **Slow runs**: on Stryker, narrow `-m` or raise concurrency with `-c <n>`. For a long
  gap-closing loop, consider the Mutato variant (see Engines).
- **Mutato on a newer SDK only**: its tool targets .NET 10; with only a later runtime installed,
  set `DOTNET_ROLL_FORWARD=Major` for the command.
