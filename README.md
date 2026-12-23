**English** | [Русский](README.ru.md)

# orchestration-router

> **Archived, no longer developed.** Its useful part, checking how much of a subscription is left before an agent takes a task, now lives in [agent-crew](https://github.com/GredesCerber/agent-crew).

**Give a big job to one AI agent, and it splits the work between the others without letting them edit the same files.**

![plan_wave.py on four demo tasks: two can start now, one waits because it would edit the same files, one waits for another task](docs/images/wave.svg)

**A host-neutral skill for AI coding agents that splits a large piece of work across the executors you have: the host's own subagents, Claude Code CLI, Codex CLI and APIs you have authorized.**

Whichever agent loads the skill (Codex, Claude Code or another harness) becomes the coordinator, and every other agent CLI becomes an executor. The coordinator finds what is available, routes each task to the executor that has the right tool, picks the model and reasoning effort, checks remaining usage limits, keeps two workers from writing the same files, and accepts results only after checking the artifacts.

It ships as a plugin for both Codex and Claude Code: a `SKILL.md` with YAML front matter, reference docs and a few offline Python scripts with no third-party dependencies.

## Why

Running several coding agents at once is easy to start and hard to keep under control:

- you do not know which agents, models and tools are actually available on this machine;
- some tools exist in only one place (image generation in Codex, your skills and MCP servers in Claude Code);
- a strong model gets spent on searching files, or a weak one gets a design decision;
- a subscription runs out in the middle of a wave because nobody checked the weekly limit;
- two workers edit the same file, share a port or a database, or resume the same session;
- a worker reports "done" and nobody checks the diff.

The skill turns this into a fixed procedure for the coordinating agent, with small scripts for the parts that should not depend on a model's judgment.

## Features

- **Executor discovery without running a model.** `scripts/discover.py` lists the agent CLIs on PATH, their versions and visible capabilities (for example Codex image generation). It never starts a model run and never reads credentials.
- **Routing by capability, then by model.** A task goes where its tool lives (images and Codex apps through `codex exec`, Claude skills and subagents through `claude -p`); only then are the model and effort chosen inside that executor, by the difficulty of the task itself rather than of the whole project.
- **One launcher for every OS.** `scripts/launch.py start | status | wait` starts a Claude Code or Codex worker in the background the same way on Windows, macOS and Linux: arguments as a list (no shell quoting), the task packet on stdin, a read-only or write role, an optional git worktree, logs and `run.json` in a run folder. It cannot request permission-bypass flags.
- **Usage limits.** `scripts/claude_usage_statusline.py` (optional) saves the percentages of the Claude 5-hour and weekly windows from the status line; `scripts/codex_usage.py` reads the last known Codex limits from local logs. Exhausted pools are removed from routing, and an unknown limit stays unknown.
- **Wave planning.** `scripts/plan_wave.py` takes a task manifest and proposes the next wave, taking into account dependencies, file ownership, ports and databases, the worker cap and shared quota pools. It only proposes and starts nothing.
- **Templates.** A task packet for a worker, the worker's handoff report, and a task ledger with the states `queued → reserved → running → review → done`.
- **Native subagents.** Notes on the Claude Code `Agent` tool (model, effort, worktree isolation) for cloud sessions, where a CLI worker is the wrong choice.

## Install

Codex:

```bash
codex plugin marketplace add GredesCerber/orchestration-router
# then install orchestration-router from the Codex plugins UI
```

Claude Code:

```text
/plugin marketplace add GredesCerber/orchestration-router
/plugin install orchestration-router@gredescerber
```

To use both hosts, keep one copy and link the other to it. On Windows use a junction: `New-Item -ItemType Junction -Path $HOME\.claude\skills\orchestration-router -Target $HOME\.codex\skills\orchestration-router`.

Any other agent: have it read `plugins/orchestration-router/skills/orchestration-router/SKILL.md`. Paths inside the skill are relative.

Requirements: Python 3.10+, standard library only.

### Claude limits in the status line (optional)

This step changes your global Claude Code settings. Add to `~/.claude/settings.json`:

```json
"statusLine": {"type": "command", "command": "python -B <path-to-skill>/scripts/claude_usage_statusline.py"}
```

The script prints a line such as `Opus | 5h 24% | 7d 41%` and writes `~/.claude/usage-snapshot.json`. The file holds only the percentages and reset times.

## Usage

Ask the agent that has the skill in your own words, for example:

- "Find the available agents and plan this backlog across them."
- "Give the implementation to Claude and the images to Codex."
- "Check the remaining Claude and Codex limits before the next wave."

The scripts also run by hand, from `plugins/orchestration-router/skills/orchestration-router/scripts`:

```bash
python -B discover.py                                # which agent CLIs are on this machine
python -B plan_wave.py ../assets/wave.example.json   # propose the next wave
python -B launch.py start --engine claude --role read --task-id demo \
  --run-dir ./runs/demo --cwd . --packet ./packet.txt --dry-run   # print the exact command, start nothing
```

## Tests

```bash
cd plugins/orchestration-router/skills/orchestration-router/scripts
python -B -m unittest test_plan_wave test_usage_scripts test_launch
```

33 tests; they use no network and call no model.

## Repository layout

| Path (inside `plugins/orchestration-router/skills/orchestration-router/`) | What it is |
|---|---|
| `SKILL.md` | The coordinator's procedure: restore state, build the pool, check usage, route, schedule, delegate, accept, keep the ledger |
| `references/executors.md` | How to start subagents, Claude Code and Codex; routing by capability |
| `references/routing.md` | Choosing the model and reasoning effort |
| `references/usage-limits.md` | Reading remaining limits without breaking access rules |
| `references/planner.md` | The manifest format for `plan_wave.py` |
| `references/sources.md` | The documentation the skill relies on |
| `assets/` | Packet, handoff and ledger templates, an example manifest |
| `scripts/` | Discovery, launcher, planner, usage readers, tests |
| `agents/openai.yaml` | The skill card for the Codex UI |

The plugin manifests are in `plugins/orchestration-router/.claude-plugin/` and `.codex-plugin/`; the marketplace files are in `.claude-plugin/` and `.agents/plugins/` at the repository root.

## Limitations

- The skill is instructions plus offline scripts, not a service. It holds no locks and does not enforce budgets by itself.
- `launch.py` was checked on Windows with one small read-only run each of `claude` and `codex` (21.10.2026). macOS and Linux use the same code path but were not run.
- Image generation through `codex exec` was checked with one trial run (21.10.2026). Codex apps such as Canva through `codex exec` were not checked.
- The Codex log format that `codex_usage.py` reads is undocumented and may change; the script then reports "not found".

## License

MIT. See [LICENSE](LICENSE).
