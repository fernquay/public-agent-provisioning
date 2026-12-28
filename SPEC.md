# Specification for public-agent-provisioning

## Purpose

A forkable template that provisions an AI coding agent with rules, pinned
community skills, MCP tool servers, and five layers of enforcement, where
every layer is owned by a maintained tool and this repository holds only the
wiring. It contains no agent, no model, no product logic, and zero lines of
guard code.

The design goal is a guardrail set that keeps working when nobody is looking
after it. A hand-written check rots quietly. A pinned, renovated, upstream tool
gets patched by people who are paid to patch it.

## What this is

- **A layered enforcement pattern.** Rules read every turn, then skills read on
  demand, then a hook that intercepts a tool call before it runs, then git
  guards that block a commit or a push, and floor tests that prove the secret
  hook still fires. Each layer catches what the layer before it missed.
- **A working example, not pseudocode.** Every layer is wired and runnable in
  this repository.
- **A fork point.** Seven lines in `.rulesync/rules/overview.md` are tagged
  **default** because they are starting positions, and two of those lines state
  a soft figure and a hard one, so the seven tags carry nine values between
  them. The two skills under `.rulesync/skills/` are worked examples meant to be
  replaced.

## What this is not

- **Not an installable package.** There is no `npm install
  public-agent-provisioning`, no version to pin and no upgrade path to track, so
  fork it and delete what does not fit your stack. See "Locked decisions" for
  why.
- **Not a multi-agent framework.** It does not orchestrate agents, route tasks,
  or manage a fleet. It constrains what one agent working in one git repository
  can get past.
- **Not a claim that any mechanism here is new.** Secret scanning, hook
  managers, and agent rule generators all existed first, and `PRIOR-ART.md`
  names them with live star counts. What this repository contributes is the
  wiring.
- **Not a complete policy set.** Your line budgets, your validation libraries,
  and your search order for prior art are not this project's to guess. The seven
  **default** tags mark exactly where to make those calls.
- **Not fail-closed at the hook layer, and honest about it.** The tool-call
  hook is `betterleaks` behind `jq`, invoked straight from configuration. When
  either is absent from `PATH` the command does not exit 2, the agent host reads
  any other exit as allow, and the write goes through unscanned. The lefthook jobs and
  `tests/hooks.test.mjs` are the cover.
- **Not dependency free.** It needs the tools in the next section.

## Real dependencies

| Tool | Needed by | Installed how |
|---|---|---|
| `git` | every layer | already present |
| Node 22 or later | `rulesync`, the floor tests | your own package manager |
| `lefthook` | the git guards | your own package manager |
| `betterleaks` on `PATH` | the tool-call hook and the git guards | your own package manager |
| `jq` on `PATH` | the tool-call hook, to decode the payload | your own package manager |
| Vale | prose linting, on every push and on demand (`npm run docs`) | your own package manager |
| Chrome | the `chrome-devtools-mcp` server, when an agent uses it | your own package manager |
| `oh-my-openagent` | OpenCode only: orchestrator, background subagents, stop continuation, hash-anchored edits | pinned in `opencode.jsonc` (`plugin`); OpenCode fetches it on first start, `.omo/omo.jsonc` configures it |

## Locked decisions

### Every layer has a maintained owner

Adding a hand-rolled layer is the change that needs a written justification, not
the other way round. Search npm, PyPI, crates.io, and the vendor's own docs
first, and record what you adopted.

The bar for writing code here is a constraint no maintained tool covers. Being
unaware of a package is not evidence that none exists.

### A check blocks, or it does not exist

Every check either exits non-zero and stops the operation, or it is deleted. A
failing check that prints a warning and lets the change through is a rule with
extra steps, and it is the exact failure this repository exists to rule out.

### Generated files are committed, and the push job fails on drift

The files agents actually read are committed rather than generated at
clone time, so a reader can see what an agent sees without installing
anything. That
choice makes hand-editing possible, so a job has to catch it.

The pre-push job in `lefthook.yml` runs `rulesync install --frozen`, so the
community skills are compared too, and then `rulesync generate --check --delete`,
which regenerates in memory, compares against what is on disk, and exits 1 on any
change in meaning or any leftover file, writing and deleting nothing. `.gitattributes` forces LF checkouts, because a Windows CRLF
checkout of the community skill files otherwise reads as drift.

### One source of truth for agent config

`rulesync.jsonc` plus `.rulesync/` produce every generated
file across 9 agents—rules, skills, hook registrations, permissions, and
MCP server entries. Editing a generated file by hand is the banned move,
because the edit survives only until the next generate and then vanishes with
no error.

The community skills among those sources are pinned, not vendored.
`rulesync.jsonc` names each skill and its source pin, `npx rulesync install`
fetches them into a gitignored cache, and `rulesync.lock` records the resolved
commit and a per-skill integrity hash. `rulesync install --frozen` refuses a pin
change that skipped `install --update`.

`.vale.ini` scopes prose linting out of every generated file for the same
reason. A Vale fix applied to `AGENTS.md` would be discarded by the next
generate.

Four sections do that, one per generated shape, and the source files under
`.rulesync/` stay linted. Adding a target to `rulesync.jsonc` writes another
copy of the same prose, so that target's directory has to join the brace list in
`.vale.ini` at the same time.

### The plan lives in files, and the stop gate enforces it

The pinned `planning-with-files` skill supplies the discipline: `task_plan.md`,
`findings.md`, and `progress.md` on disk, instead of any agent's built-in todo
tool. `.rulesync/hooks.jsonc` registers the skill's own scripts at session
start (create the first plan), on every prompt (re-inject it), before
compaction (remind the agent to save its progress), and on stop (refuse to end a turn while a phase is
`in_progress`, failing open on no plan, `PLANNING_DISABLED=1`, no file written
since the last block, or 20 blocks on one plan). After each file write it adds
the ledger line the gate counts, and re-attests a plan the agent just edited,
because the skill refuses to inject a plan that no longer matches its hash.
A `preToolUse` entry blocks the native todo tools by name with exit 2.

The registrations live here and not in the skill because rulesync strips hook
declarations from skill frontmatter when publishing, so installed-but-silent is
the failure mode. The todo-tool
block is a hook rather than a permission because rulesync's permission model
has no key that denies a named tool; a `claudecode.permissions.deny` list is
silently dropped (verified against 16.14.0).

## Removing or replacing a layer

Forks copy this repository once and never receive updates, so nothing here can break a fork in place. Inside this repository, removing or replacing something follows four rules:

- The commit that removes a layer, a pinned skill, an MCP server or a script also removes every caller: `lefthook.yml`, the generated agent files (regenerated and committed, since the push job fails on drift) and the lines in this document and `README.md` that name it.
- A replacement ships in the same commit as the removal. No second copy is kept for compatibility.
- The commit message says what went and what replaced it, so someone comparing their fork against this repository sees the change in `git log`.
- `PRIOR-ART.md` moves a removed tool from "Dependencies" to the tools looked at and not adopted, with why it left, so the next reader does not adopt it again without knowing.

## Escape hatches

Every escape hatch below belongs to a maintained tool, and none of them force a
written reason. That is worth stating plainly, because the previous version of
this document locked in the decision "an exception is a written reason, never a
bare flag" and then cited a table of five bare environment-variable flags as its
evidence.

| Escape hatch | Layer it opens | Records a reason |
|---|---|---|
| `betterleaks:allow` comment on the line | tool-call hook and git guards | no, bare marker |
| A filter in `.betterleaks.toml`, passed with `--config` | git guards | only if you write a comment beside it |
| `<!-- vale off -->` | prose lint | no |
| An `allow` entry in `.rulesync/permissions.jsonc` | permission boundary | only if you write a comment beside it |
| `git commit --no-verify`, `git push --no-verify` | the git guards | no, and the permission layer denies the usual spellings to agents; a pattern cannot catch every one, such as `git commit -an` |

## Invariants

- **The secret hook has a test pair.** `tests/hooks.test.mjs` feeds the
  declared command a key and ordinary work, for every tool in the matcher, and
  reads both out of `.rulesync/hooks.jsonc`, so a tool added to the matcher is
  exercised or the suite fails. These floor tests are the only tests kept.
- **No credential, host, IP address, or account-specific path is committed
  here.** `.rulesync/permissions.jsonc` denies reads and writes of `.env`, `**/.ssh/**`,
  `**/credentials/**`, and twelve more patterns at the permission boundary,
  where an agent cannot negotiate with it.

## Known gaps

| Gap | Why it matters | The maintained fix |
|---|---|---|
| `delete: false` in `rulesync.jsonc` | Renaming a rule or a skill leaves the old generated copy on disk until the push job refuses it | Run `npx rulesync install --frozen && npx rulesync generate --delete` after any rename. Without the install, `--delete` removes every community skill |
| The hook scans the whole tool-call payload, `old_string` included | An `Edit` that REMOVES a leaked secret from a file is blocked too, because the secret appears in the payload's `old_string` | Deliberate; safe by default. Add a `betterleaks:allow` comment on the line first, or delete the whole line in an editor rather than through the agent |
| A push checks links only in the documents it changes (shared checks, `lychee`) | Renaming a file leaves a dead reference in a document nobody touched | `lefthook run audit` lists the dead links of the whole repository |
| The permission entries in `.rulesync/permissions.jsonc` have no test pair | The agent host enforces them, so nothing in this repository can invoke one and watch it refuse | No maintained runner exists for it. The drift check proves the entries reach every generated file, and the host is what acts on them |
| The secret hook never runs on OpenCode | The matcher names `Write` and `Edit`, and OpenCode's tool names are lowercase, so the scan never starts. Adding the lowercase names would not help: rulesync 16.14.0's generated plugin does not pipe the payload into the command | An upstream fix in rulesync's OpenCode hook template, then the lowercase names. Until then the commit job is OpenCode's real secret gate |
| The generated Codex rules match nothing | rulesync copies patterns such as `rm -rf *` into `.codex/rules/rulesync.rules`, and Codex compares each word literally, so no `bash` deny reaches Codex | An upstream fix in rulesync's Codex translation. Until then Codex's own sandbox is what covers shell commands; `codex execpolicy check` shows which rule matches |
| The planning hooks run POSIX `sh` | On a Windows host whose agent runs hooks through cmd.exe rather than Git Bash's sh, they do nothing: no plan is created or injected, and the stop goes through ungated. The secret hook and the todo block work in both shells | The skill ships PowerShell twins (such as `check-complete.ps1 -Gate`); wire them in `.rulesync/hooks.jsonc` if your host resolves hooks through PowerShell. Claude Code on Windows runs hooks through Git Bash, which covers the default case |
| Antigravity CLI gets a partial planning gate and no project-scope permissions | rulesync skips `sessionStart`, `beforeSubmitPrompt`, and `preCompact` for `antigravity-cli`, so no plan auto-creates or re-injects there (the Stop gate and todo block still fire); its permissions are supported in `--global` mode only, so the deny list does not reach it from this repository | Upstream feature coverage in rulesync. The rules prose and the on-disk plan files carry the discipline meanwhile |
| The OpenCode parity layer reaches OpenCode alone | `oh-my-openagent` is an OpenCode plugin, so the orchestrator, background subagents and stop continuation it adds exist on no other target; Claude Code has them natively, the rest do not | Nothing to do for Claude Code. For Codex CLI the same project ships a Light edition; it is not pinned here because its installer rewrites Codex permissions, which `.rulesync/permissions.jsonc` owns |
| rulesync drops hook events a target cannot express | Cline gets no stop gate and no todo block, and its generated scripts drop what a hook prints, so no plan is injected there. Copilot gets no todo block, `postToolUse` or `preCompact`, so an edited plan is not re-attested there and the gate blocks once per plan | Upstream feature coverage. The plan files themselves are agent-agnostic, so nothing is lost from disk |

Renovate lists npm and OpenCode plugin updates in its dependency dashboard. An
update opens a pull request once someone approves it there; none merges itself,
because no CI runs on pull requests. A person or a vetting agent reads each one
and merges it. Renovate does not follow the skill pins in `rulesync.jsonc`:
raise those with `npx rulesync install --update`.
