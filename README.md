# public-agent-provisioning

This is a simplified starting point, not a full copy of a working setup.

**One folder that provisions nine AI coding agents with rules, skills, tools,
and guardrails—and every moving part is owned by maintained software, not by
you.**

Fork this repository, run four commands, and Claude Code, Codex CLI, Cursor,
GitHub Copilot, Cline, OpenCode, Grok CLI, Google Antigravity CLI, and
anything that reads the plain `AGENTS.md`
standard all wake up with the same operating rules and skills, two MCP tool
servers—MCP is the Model Context Protocol, the standard by which an agent
calls external programs, here one that drives Chrome and one that edits Office
files—a hook that refuses to write a credential into a file, git hooks
that refuse to commit or push one, and a file-based planning discipline. On
agents with a stop hook, its stop gate keeps an agent from ending a turn with
work still marked in progress. `SPEC.md` lists which agent lacks which part.

This repository contains **zero hand-rolled code**. Nothing here detects a
secret, parses a payload, or installs a git hook. `betterleaks` detects, `jq`
parses, `lefthook` installs, `rulesync` writes the agent config, and the pinned community skill
packages are fetched from their own repositories. What lives here is
configuration, documentation, and the tests that prove the secret hook still
refuses a key.

## The layers

| Layer | Maintained owner | Fires | You edit |
|---|---|---|---|
| Rules, read every turn | `rulesync` | every turn, unconditionally | `.rulesync/rules/overview.md` |
| Skills, read on demand | `rulesync`, pinned to four upstream skill packages | when a conversation matches a skill description | `rulesync.jsonc` (`sources`), `.rulesync/skills/` |
| Planning gate | `rulesync` registers it; the scripts are the pinned `planning-with-files` skill's own | on session start, on every prompt, and on every attempted stop | `.rulesync/hooks.jsonc` |
| MCP tool servers | `rulesync` registers them; Google and iOfficeAI ship them | when the agent reaches for a browser or an Office file | `.rulesync/mcp.jsonc` |
| OpenCode parity layer | `oh-my-openagent`, pinned as an OpenCode plugin | when OpenCode delegates, edits, or tries to stop early | `opencode.jsonc` (`plugin`), `.omo/omo.jsonc` |
| Tool-call hook | `rulesync` registers it; the command IS `betterleaks`, fed by `jq` | the instant before a file write runs | `.rulesync/hooks.jsonc` |
| Git guards | `lefthook` running `betterleaks` | on `git commit` and `git push` | `lefthook.yml` |
| Floor tests | `node:test`, Node standard library | before every push and on demand | `tests/` |

Rules, skills, and MCP servers are what an agent reads and reaches for. The
hook and the git guards are what stop it whether or not it
read them.

```mermaid
flowchart LR
    A["Agent writes a file"] --> B["PreToolUse hook: betterleaks scans the payload"]
    B -->|finding| X["exit 2, write refused"]
    B -->|clean| C["File lands on disk"]
    C --> D["git commit"]
    D -->|betterleaks finds a key| Y["exit 1, commit refused"]
    D -->|clean| E["git push"]
    E --> F["pre-push: betterleaks, drift check, floor tests"]
```

## Quickstart

Each tool is a one-line install:

| Tool | Windows | macOS | Linux |
|---|---|---|---|
| `git` | usually present | usually present | usually present |
| Node 22 or later | `winget install OpenJS.NodeJS.LTS` | `brew install node` | your package manager |
| `betterleaks` and `lefthook` | install from the [betterleaks](https://github.com/betterleaks/betterleaks) and [lefthook](https://github.com/evilmartians/lefthook) releases or your package manager | `brew install betterleaks lefthook` | same releases |
| `jq`, which decodes the payload for the secret hook | `winget install jqlang.jq` | `brew install jq` | your package manager |
| `vale`, needed to push: the pre-push job checks the prose | `winget install errata-ai.Vale` | `brew install vale` | [releases](https://github.com/errata-ai/vale/releases) |
| `osv-scanner`, needed to push a lockfile change | `winget install Google.OSVScanner` | `brew install osv-scanner` | [releases](https://github.com/google/osv-scanner/releases) |

Then:

```bash
git clone https://github.com/<your-fork>/public-agent-provisioning.git
cd public-agent-provisioning
npm ci                     # rulesync and lefthook, at the locked versions
npx rulesync install       # fetch the pinned community skills (rulesync.lock decides the versions)
lefthook install           # writes the pre-commit and pre-push hooks
```

Open the folder with any of the nine agents and it is provisioned. Nothing
else to configure: the generated files are committed, so the agents work even
before the commands above finish—the commands make the guards and skill
sources live on your machine.

If `npx rulesync install` hits a GitHub rate limit, give it a token—with the
GitHub CLI that is `GITHUB_TOKEN=$(gh auth token) npx rulesync install`, and
without it any personal access token in `GITHUB_TOKEN` works.

### Prove the guards, both of them

On Windows, run these blocks in Git Bash, which installs with git; they use
shell syntax PowerShell does not speak.

Try to commit a credential. The fake key is assembled from three fragments at
run time, so the twenty character string never sits in this file and this
README does not trip the repository's own scanner.

```bash
printf 'aws_access_key_id = %s%s%s\n' AKIA 3XQZP7RB 2NLKWJ4C > leak.md
git add leak.md
git commit -m "quickstart proof"
```

The commit is refused, `HEAD` does not move, and `leak.md` stays staged so no
work is destroyed.

Clean up before doing anything real.

```bash
git restore --staged leak.md
rm leak.md
```

The same scanner sits in front of the agent's own file writes, one step before
git ever sees the content—and it is not a script, it is `betterleaks` itself,
reading the tool call's payload, which `jq` decodes from stdin. Feed it the payload an agent
host sends and read the exit code:

```bash
printf '{"tool_name":"Write","tool_input":{"file_path":"leak.md","content":"aws_access_key_id = %s%s%s"}}' \
  AKIA 3XQZP7RB 2NLKWJ4C | jq -r --stream last | betterleaks stdin -v --no-color --no-banner --redact --exit-code 2 1>&2
echo "exit $?"
```

It prints the finding redacted, then `exit 2`.

Exit code 2 is the only value an agent host reads as `stop, do not run this
tool call`. The finding names the rule and never the secret, because that
message goes back into the agent's own transcript.

## What you get, and what you fill in

| | Count | Where |
|---|---|---|
| Agent config files written for you | across 9 agents | root `AGENTS.md`, `CLAUDE.md`, `.mcp.json`, and `opencode.jsonc`, plus `.claude/`, `.cursor/`, `.codex/`, `.cline/`, `.clinerules/`, `.opencode/`, `.agents/`, `.grok/`, `.vscode/`, and `.github/` |
| Source files that produce them | | `rulesync.jsonc` plus `.rulesync/` |
| OpenCode plugin config, not generated | 1 | `.omo/omo.jsonc` |
| Community skills, pinned and locked | from 4 upstream packages | `rulesync.jsonc` (`sources`), `rulesync.lock` |
| MCP tool servers | 2 | `.rulesync/mcp.jsonc` |
| Guard code you own and maintain | **0 lines** | |
| Lines you are expected to change | 7, tagged **default**, carrying 9 values | `.rulesync/rules/overview.md` |
| Example skills to replace with real ones | 2 | `.rulesync/skills/` |
| Floor tests for the secret hook | 1 file | `tests/hooks.test.mjs` |

The nine agents are Claude Code, OpenAI Codex CLI, Cursor, GitHub Copilot,
Cline, `opencode`, Grok CLI, Google Antigravity CLI, and anything that reads
the plain `AGENTS.md` standard.

Editing a generated file by hand is the one banned move. The `--check` mode of
`rulesync` regenerates in memory, compares, and exits 1 on any change in
meaning. The pre-push job in `lefthook.yml` runs it after
`npx rulesync install --frozen`, so an edited community skill is caught too.

## The MCP servers

Two tool servers, declared once in `.rulesync/mcp.jsonc` and written into each
agent's native format. Both launch through `npx`, so the only prerequisite is
Node; the first cold start of each downloads its package.

- **[`chrome-devtools-mcp`](https://github.com/ChromeDevTools/chrome-devtools-mcp)**,
  by the Chrome DevTools team. The agent drives a real Chrome: navigate,
  click, fill forms, take screenshots, read the console and the network.
  Needs Chrome installed. Google collects usage statistics by default; add
  `--no-usage-statistics` to its `args` entry to opt out.
- **[OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)**, by iOfficeAI,
  Apache-2.0. The agent reads and edits `.docx`, `.xlsx`, and `.pptx` files
  with no Microsoft Office installed. The npm package is the scoped
  `@officecli/officecli`; the unscoped `officecli` on npm is an unrelated
  project.

Cline is the one agent that gets no MCP entry from this repository: rulesync
can only write Cline's MCP settings into your home directory, not into a
repository. Run `npx rulesync generate --global --features mcp --targets cline`
yourself if you use Cline and want the servers.

## The skills

The community skills arrive from four pinned sources, listed skill-by-skill in
`rulesync.jsonc`:

- **[`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills)**
  (MIT): general engineering skills—test-driven development, debugging
  and error recovery, security and hardening, code review, performance,
  planning, and the rest.
- **[`anthropics/skills`](https://github.com/anthropics/skills)** (Apache-2.0
  per skill): `skill-creator`, `mcp-builder`, `claude-api`, `webapp-testing`,
  `frontend-design`.
- **[`vale-cli/agent-tools`](https://github.com/vale-cli/agent-tools)** (MIT,
  Vale's own org): the skills that let an agent set up and run Vale instead of
  guessing at prose style.
- **[`OthmanAdi/planning-with-files`](https://github.com/OthmanAdi/planning-with-files)**
  (MIT): the file-based planning discipline—`task_plan.md`, `findings.md`,
  `progress.md`—that replaces every agent's built-in todo tool. See the next
  section.

`npx rulesync install` resolves each pin to a commit and records per-skill
integrity hashes in `rulesync.lock`, which is committed. Install with
`--frozen`, and what a fork gets is byte-for-byte what the lockfile names. Bump
everything with `npx rulesync install --update`, then read the diff before
committing it.

The two skills under `.rulesync/skills/` are worked examples meant to be
replaced with your own.

## The plan is a file, and the agent cannot walk away from it

Every agent CLI ships its own throwaway planner—Claude Code calls it
`TodoWrite`, OpenCode `todowrite`, Codex CLI `update_plan`—and none of those
plans survive a crash, a context compaction, or a hand-off to a different
agent. Here the plan is three files on disk, from the pinned
`planning-with-files` skill: `task_plan.md` (phases and statuses),
`findings.md` (what was learned), `progress.md` (what was done).

The hook registrations in `.rulesync/hooks.jsonc` make the files real rather
than advisory, and every command they run is the vendor's own script:

- **Session start** creates the first plan if none exists. Without this the
  skill installs everywhere and fires nothing, because deciding to plan was
  left to the model's judgment.
- **Every prompt** re-injects the current plan into context, so a long
  session cannot drift away from it.
- **After every file write** the agent is reminded to update the files, the
  write is counted as progress for the stop gate, and a changed plan is
  re-attested. The skill injects only a plan that matches its stored hash, so
  after you edit `task_plan.md` by hand, run
  `sh .claude/skills/planning-with-files/scripts/attest-plan.sh`.
- **Before compaction** reminds the agent to bring the files up to date, so
  the plan survives the exact moment memory is thrown away.
- **Stop** is the gate: the agent is refused permission to end its turn while
  any phase is still `in_progress`. The refusal names the unfinished phase.
  It fails open on the cases that must not trap a session—no plan directory,
  `PLANNING_DISABLED=1` in the environment, no file written since the last
  refusal, or 20 refusals on one plan.

A `preToolUse` registration closes the loophole: where the agent supports a
tool matcher (not Cline or Copilot), the built-in todo tools are blocked outright (exit 2), with a message pointing at the file
plan, so there is exactly one place a plan can live.

The skill's own hook declarations (in its `SKILL.md` frontmatter) are
stripped by `rulesync` on publish, which is why the registrations live in
`.rulesync/hooks.jsonc`. A planning system that silently degrades to decoration is
the failure mode this layer exists to prevent.

## OpenCode gets the same harness

OpenCode reads every layer above, but stock OpenCode has no orchestrator, no
background subagents, no Stop hook that can keep a turn going, and no edit
safety for weaker models. Those four are what make Claude Code feel finished,
and they exist for OpenCode as one maintained package:
[`oh-my-openagent`](https://github.com/code-yeongyu/oh-my-openagent). It is
pinned as an OpenCode plugin in `opencode.jsonc` and configured from
`.omo/omo.jsonc`, the project-scope file the plugin reads before the one in
your home directory.

The configuration does two things, and the second is the one that matters:

- **Enables** `hashline_edit`, the hash-anchored edit tool that stops a weaker
  model from corrupting a file it read a moment ago.
- **Disables** every plugin hook that duplicates a layer this repository
  already owns. The plugin's Claude Code hook bridge is off because
  `rulesync` already writes the same registrations into
  `.opencode/plugins/rulesync-hooks.js`; on, every event would run `betterleaks`
  and the stop gate twice. Its todo hooks are off because the todo tools are
  refused and the plan lives in files. Its rules injector is off because
  OpenCode already reads `AGENTS.md`. Its update checker and startup toast are
  off because Renovate owns updates. `.omo/omo.jsonc` names each hook and the
  owner that replaces it.

No model is set. OpenCode is the bring-your-own-model target, so every plugin
agent inherits whatever `opencode.jsonc` or your OpenCode default names. To
pin one per agent, add an `agents` block to `.omo/omo.jsonc` using a name from
`opencode models`.

Renovate bumps the pin through the same dashboard and pull request path as the
npm dependencies.

## Supply chain posture

Third-party code is pinned, except the two MCP servers (`.rulesync/mcp.jsonc`
starts them at their newest release) and the shared code checks (`ref: v1`):

- **Skills**: every source in `rulesync.jsonc` is pinned to a tag or a commit
  SHA, and the committed `rulesync.lock` records the resolved commit and a
  per-skill integrity hash. `npx rulesync install --frozen` refuses anything
  that does not match.
- **npm**: `package-lock.json` is committed and `npm ci` installs from it.
- **Updates are read, not trusted**: Renovate lists npm and OpenCode plugin
  updates in its dependency dashboard and opens a pull request for each one
  approved there, which a person or a vetting agent reads. Skill pins are
  raised by hand with `npx rulesync install --update`.

The runtime guards stack: the `preToolUse` betterleaks scan stops a secret at
the tool call, the lefthook commit and push jobs stop it at git, the
permission layer denies reads and writes of credential paths, and GitHub push
protection is the remote-side backstop. Known gaps are in `SPEC.md`.

## Checks

`lefthook.yml` adds its own jobs to the
[shared code checks](https://github.com/shared-code-checks/code-checks), which
it reads at `v1`, its newest release: a check that those are readable, the drift
check (`rulesync install --frozen`, then `rulesync generate --check`), `vale`, and the floor
tests (`npm test`, the secret hook). The shared list runs Betterleaks on staged
files at commit and on the pushed commits, plus code and package checks on the
files you changed. Run `lefthook install` once per clone.

## Fork it

1. Use this repository as a template, not a submodule. There is no upstream to
   track and no version to pin.
2. Rewrite the seven lines tagged **default** in `.rulesync/rules/overview.md`.
   They carry nine values, because two of the lines carry two figures each.
   Line budgets, the search order for prior art, and the validation libraries
   are starting positions, not law.
3. Replace the two example skills with your own, then run
   `npx rulesync install --frozen && npx rulesync generate --delete` so the old generated copies go away rather
   than lingering where agents keep reading them.
4. Prune the skill lists in `rulesync.jsonc` to your stack—a frontend-less
   service does not need `frontend-ui-engineering`—and re-run
   `npx rulesync install && npx rulesync generate --delete`.
5. Add or remove MCP servers in `.rulesync/mcp.jsonc`. A server you can launch
   from a command line is one `command`/`args` entry away from every agent.
6. Loosen `.rulesync/permissions.jsonc`. The `bash` catch-all is `ask`, which is
   deliberately annoying on a first run. Add `allow` entries for the commands
   your stack runs constantly instead of flipping the catch-all.
7. Commit once before you trust any of it, so the hooks in `lefthook.yml` run.

## Prior art

Agent guardrails already exist and several are good. `PRIOR-ART.md` lists what
each project is for, which of them this repository now depends on, and the live
star counts and last-push dates behind those calls.

## Design decisions

`SPEC.md` states the decisions that are locked, the escape hatches that
actually exist, the fail-open trade the hook makes and what covers it, and the
things this repository is not.

## License

MIT for this repository, see `LICENSE`. The community skills stay under their
upstream licenses: `addyosmani/agent-skills` and `vale-cli/agent-tools` are
MIT, and each pinned `anthropics/skills` skill ships its own Apache-2.0
`LICENSE.txt`, which the generated copies include. The MIT license texts for
the other two sources are not inside the copied skill folders—rulesync
copies each skill's files as upstream lays them out, and upstream keeps the
license at the repository root—so `rulesync.lock` records the exact upstream
commit each skill came from, and this paragraph is the attribution pointing at
them.
