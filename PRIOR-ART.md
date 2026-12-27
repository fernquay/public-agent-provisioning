# Prior art

Every layer of this repository is owned by somebody else's tool. This file names
them, says what each one is for, and separates the ones this repository now
depends on from the ones it looked at and did not adopt.

Star counts, last-push dates, and licences were read from the GitHub REST API
on 2026-08-22 and refreshed for the new rows on 2026-08-23, not from memory.
The previous version of this file was dated 2026-08-04 and its verdicts were
written to justify building something. This repository now adopts rather than
builds, so the verdicts changed.

## Dependencies

These are wired in. Removing one removes a layer.

| Project | Stars | Last push | Licence | What it is for here |
|---|---|---|---|---|
| [`dyoshikawa/rulesync`](https://github.com/dyoshikawa/rulesync) | 1,334 | 2026-08-21 | `MIT` | Writes rules, skills, hook registrations, permissions, and MCP server entries for every agent in `rulesync.jsonc` from one source directory, and fetches the pinned skill sources into `rulesync.lock`. Owns the rules, skills, hook, and MCP layers |
| [`evilmartians/lefthook`](https://github.com/evilmartians/lefthook) | 8,702 | 2026-08-21 | `MIT` | Installs and runs the git hooks from `lefthook.yml`. Owns layer 4 |
| [`betterleaks/betterleaks`](https://github.com/betterleaks/betterleaks) | | | `MIT` | Secret detection, from the author of gitleaks. It IS the tool-call hook and does the detecting for the git guards |
| [`jqlang/jq`](https://github.com/jqlang/jq) | | | `MIT` | Decodes the JSON payload in front of `betterleaks` in the tool-call hook, so a key at the start of a line is seen |
| [`ChromeDevTools/chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 49,597 | 2026-08-23 | `Apache-2.0` | The Chrome team's own MCP server. Gives every agent a real browser: navigate, click, screenshot, console, network |
| [`iOfficeAI/OfficeCLI`](https://github.com/iOfficeAI/OfficeCLI) | 29,072 | 2026-08-13 | `Apache-2.0` | Reads and edits `.docx`, `.xlsx`, and `.pptx` with no Office installed, and ships its own MCP server (`officecli mcp`). The npm package is the scoped `@officecli/officecli` |
| [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | 89,206 | 2026-08-21 | `MIT` | Most of the pinned community skills, general software engineering discipline |
| [`anthropics/skills`](https://github.com/anthropics/skills) | 171,113 | 2026-08-21 | `Apache-2.0` per skill | 5 pinned skills: `skill-creator`, `mcp-builder`, `claude-api`, `webapp-testing`, `frontend-design`. No repository-level licence, so check each skill's own `LICENSE.txt` before adding more |
| [`vale-cli/agent-tools`](https://github.com/vale-cli/agent-tools) | 0 | 2026-08-05 | `MIT` | Vale's own agent skills for setting up and running Vale. Zero stars and vendor-official are not a contradiction; it is simply new |
| [`errata-ai/vale`](https://github.com/errata-ai/vale) | 5,990 | 2026-08-21 | `MIT` | Google style prose linting, blocking on error-level alerts |
| [`renovatebot/renovate`](https://github.com/renovatebot/renovate) | 22,312 | 2026-08-22 | `AGPL-3.0` | Lists npm and OpenCode plugin updates in a dependency dashboard, and opens a pull request for each one approved there. Skill pins are raised by hand with `npx rulesync install --update` |

`node:test` from the Node standard library runs the floor tests. It has no repository of
its own because it ships with the runtime, which is the entire reason it was
picked over a test framework.

## Considered and not adopted

| Project | Stars | Last push | What it is for | Why not here |
|---|---|---|---|---|
| [`pre-commit/pre-commit`](https://github.com/pre-commit/pre-commit) | 15,521 | 2026-08-17 | Multi-language git hook manager, the default choice in Python repositories | Manages hooks only. Every linter still has to be installed and pinned separately. See the comparison below |
| Trunk (`docs.trunk.io/cli`) | | | Git hooks plus pinned linters | Removed: closed-source command line, its stock hooks passed a found secret, and its push check skipped itself on headless POSIX. `lefthook` replaced it |
| [`gitleaks/gitleaks`](https://github.com/gitleaks/gitleaks) | 28,900 | 2026-08-19 | Secret scanner | Replaced by `betterleaks`, which takes the same `stdin` flags |
| [`nizos/probity`](https://github.com/nizos/probity) | 173 | 2026-08-16 | Test-driven-development enforcement and guardrails for Claude Code, Codex, and Copilot CLI | The closest neighbour, actively maintained, and worth reading. Narrower on purpose. It enforces one discipline rather than provisioning every layer |
| [`lucapohl-angel/ATLAS_OS`](https://github.com/lucapohl-angel/ATLAS_OS) | 68 | 2026-05-15 | Hook-driven multi-agent pipeline, one prompt to a shipped release | Different goal. An opinionated pipeline, not a guardrail set you fork into your own repository |
| [`wangbooth/Claude-Code-Guardrails`](https://github.com/wangbooth/Claude-Code-Guardrails) | 55 | 2025-09-15 | Protective hooks that stop an agent losing code, through branch protection | The branch-protection idea is good. Last pushed 11 months ago, so it is effectively unmaintained and adopting it would put the maintenance back on you |
| [`tcort/markdown-link-check`](https://github.com/tcort/markdown-link-check) | 712 | 2026-07-28 | Checks that every link in a Markdown file resolves | Not needed: the shared code checks run `lychee` on the documents a push changes. See "Known gaps" in `SPEC.md` |
| [`coo-quack/sensitive-canary`](https://github.com/coo-quack/sensitive-canary) | 22 | 2026-08-22 | Prebuilt secret-guarding hooks for agent tool calls | The closest thing to this repository's hook layer, and it re-implements gitleaks-style patterns in its own TypeScript. Owned detection code under someone else's name is still detection code that drifts; the hook here is the `betterleaks` binary itself |
| [`carlrannaberg/claudekit`](https://github.com/carlrannaberg/claudekit) | 760 | 2026-03-31 | Hook and command toolkit for Claude Code, including a file-guard | Its guard is ignore-path based rather than content scanning, it covers one agent, and it was last pushed five months ago |

## Verdict

The layered arrangement is the only part that is this repository's own idea, and
the arrangement is a config problem, not a coding problem. Rules read every
turn, skills read on demand, a hook that intercepts a tool call, and git guards
that block the commit.
