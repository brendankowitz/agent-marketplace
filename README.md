# agent-marketplace

A plugin marketplace for **GitHub Copilot CLI**, **Claude Code**, and **Kimi Code**, collecting my agents
and skills in one installable place. One canonical content set, thin per-platform
manifests — the same approach as [superpowers](https://github.com/obra/superpowers).

## Plugins

| Plugin | Contents | License |
|---|---|---|
| `pr-review-toolkit` | 6 read-only PR review agents (code quality, test coverage, silent failures, concise API documentation, type design, simplification) + `/pr-review-toolkit` command that orchestrates them all. Ported from Anthropic's Claude Code [pr-review-toolkit](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit). **Copilot CLI and Kimi Code only** — Claude Code users should use the upstream original. | Apache-2.0 |
| `discover` | Start a feature right: `create-feature`, `create-investigation` (with person-confirmed invariants), `reject-investigation` skills | BSD-3-Clause |
| `decide` | `adr-analyzer` agent + `create-adr`, `accept-adr` skills | BSD-3-Clause |
| `build` | Levelled coding agents (`fast-coding-agent` → `coding-agent` → `complex-coding-agent` → `principal-coding-agent`) + `bulk-reader` (read-only file summarization for the primary context and delegated implementers) + `coding-philosophy`, `implement-task`, `engineer-mode` skills | BSD-3-Clause |
| `review` | `well-architected-agent` + Well-Architected reviews (`wa-full-review`, `wa-security-review`, `wa-reliability-review`, `wa-performance-review`) + `technical-review` | BSD-3-Clause |
| `document` | `documentation-agent`, `persona-agent` (models your style from agent-journal sessions) + `update-documentation`, `agent-journal` skills | BSD-3-Clause |
| `experimental` | Staging area for in-development agents and skills, including `duplication-hunter-next` (with its read-only `duplication-hunter` agent) for line-, method- and architecture-level duplication in a diff or across a project, `mutation-coverage-next` for Stryker.NET mutation coverage, `property-hunt-next` for property-based correctness hunting with reproducible counterexamples and in-process fault injection, `threat-audit-next` for defensive vulnerability hunting (separate verifier in standard/deep when dispatch is available; quick and inline fallback are not independent), `user-acceptance-test-next` for recorded, video-evidenced UAT of pull requests, and `multi-session-pr-next` for a GitHub Copilot app session that orchestrates local child sessions to deliver one review-ready feature PR or a bounded product outcome across PRs. Unstable, changes without notice. Skills carry a `-next` suffix so they install alongside their stable counterparts. Current contents are listed in [plugins/experimental/README.md](plugins/experimental/README.md). | BSD-3-Clause |

The five phase plugins follow a feature-first workflow: **discover → decide → build → review → document**.
`pr-review-toolkit` and `experimental` sit outside that sequence.
See [docs/workflow.md](docs/workflow.md) for the full workflow guide (preserved from the retired template repos).
Skills both auto-apply by description and are slash-invokable (`/engineer-mode`, `/wa-security-review`, …)
in Copilot CLI, Claude Code, and Kimi Code.

## Install

Add `experimental@agent-marketplace` alongside any of the below if you want to try
in-development skills next to the stable ones. Expect it to break.

### GitHub Copilot CLI

```bash
copilot plugin marketplace add brendankowitz/agent-marketplace
copilot plugin install pr-review-toolkit@agent-marketplace
copilot plugin install build@agent-marketplace   # etc.
```

### Claude Code

```bash
claude plugin marketplace add brendankowitz/agent-marketplace
claude plugin install build@agent-marketplace   # etc.
```

`pr-review-toolkit` is intentionally **not** offered here — Claude Code already has the
official [upstream plugin](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/pr-review-toolkit)
that this one was ported from. Install that instead.

### Kimi Code

Install the six stable plugins as a single plugin — Kimi fetches the repo
directly, no release needed (`experimental` is not available on Kimi Code):

```
/plugins install https://github.com/brendankowitz/agent-marketplace
```

To install plugins individually instead, clone the repo and point Kimi at the
local marketplace catalog:

```
/plugins marketplace /path/to/agent-marketplace/.kimi-plugin/marketplace.json
```

After either install path, run `/reload` (or `/new`) to activate.

## Design notes

- **One canonical content set.** Each agent/skill exists exactly once; per-platform
  manifests (`plugin.json` for Copilot CLI, `.claude-plugin/plugin.json` for Claude Code,
  `.kimi-plugin/plugin.json` for Kimi Code, marketplace manifests in `.github/plugin/`,
  `.claude-plugin/`, and `.kimi-plugin/`) all point at the
  same files. Kimi Code additionally gets a root `kimi.plugin.json` that aggregates the
  skills/agents/commands of the six plugins listed in `.kimi-plugin/marketplace.json`
  (everything except `experimental`), because Kimi GitHub sources address whole repos (no
  subdirectory form), so `/plugins install <repo-url>` installs them all at once. That
  list is hard-coded — new plugins must be added to both files. The
  phase plugins were unified from
  [copilot-cli-code-template](https://github.com/brendankowitz/copilot-cli-code-template)
  and [claude-code-template](https://github.com/brendankowitz/claude-code-template)
  (both retired); the Copilot variants were kept as canonical because the two had
  diverged and the Copilot versions carried the newer, delegation-aware prompts.
- **`pr-review-toolkit` skips Claude Code on purpose.** It ships for Copilot CLI and Kimi
  Code but has no `.claude-plugin/plugin.json` and no entry in `.claude-plugin/marketplace.json`.
  That asymmetry is deliberate: Claude Code already ships the official upstream plugin this
  one was ported from, so publishing the port there would only duplicate identically named
  agents. Don't "fix" the missing Claude manifests. Being a port, it is also the exception
  to the two bullets below: it keeps its upstream `commands/` tree and its `tools:`
  frontmatter. See [its README](plugins/pr-review-toolkit/README.md) for the details.
- **Skills over commands.** Skills are the single format that both auto-applies and
  slash-invokes on both platforms, so the old `commands/` tree was dropped from the phase
  plugins.
- **Portable agent frontmatter.** Phase-plugin agents carry `name` + `description` only (no
  `tools:` platform dialect). The levelled coding agents additionally pin a model tier
  with Claude Code aliases — `fast-coding-agent` and `bulk-reader` → `haiku`,
  `coding-agent` → `sonnet`, `complex-coding-agent` → `opus`,
  `principal-coding-agent` → `fable`.

  Copilot CLI **does** honor per-agent `model:` — observed on CLI 1.0.84-3, where a
  subagent pinned to `claude-haiku-4.5` ran on Haiku from a `claude-sonnet-4.6` session
  (confirmed in the wire log). What it does not accept is Claude Code's short aliases, and
  an agent carrying one **fails to dispatch** rather than falling back — `Model 'haiku' is
  not available`. That bites only a *bare* dispatch: naming a Copilot model id at dispatch
  time overrides the frontmatter and runs the agent on that model, which is what the
  `implement-task` skills tell the orchestrator to do. So the five agents above get their
  tier for free on Claude Code, and on Copilot CLI the tier has to be named by the caller.
  See [#11](https://github.com/brendankowitz/agent-marketplace/issues/11).

  The aliases stay for now because the platforms share one agent file and no single string
  has been found that both accept: Claude Code takes short aliases or full Anthropic ids
  (`claude-haiku-4-5-<date>`), Copilot takes its own spellings (`claude-haiku-4.5`,
  `gpt-5-mini`, `gpt-5.6-luna`). That is a naming difference between independently
  versioned products, not a schema rule — worth retesting if either changes id format,
  because one shared id would give both platforms the cheap tier and make this compromise
  unnecessary. Copilot CLI also accepts a YAML list for `model:` and picks the first
  available id, but Claude Code's schema is a plain string, so a list is not an option.

  Behaviour on unrecognized ids is undocumented by both vendors; the dispatch failure and
  Claude Code's warn-and-keep-session-model fallback are both observed, not specified.

## Licensing

Each plugin carries its own license in its directory. `pr-review-toolkit` is a
derivative of Anthropic's Apache-2.0 plugin — see `NOTICE` and the attribution
headers in its files. The five phase plugins and `experimental` are BSD-3-Clause.
