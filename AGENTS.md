# orchestration-router

A host-neutral agent skill: the agent that loads it (Codex, Claude Code or another harness) becomes the coordinator and routes work to other executors - native subagents, Claude Code CLI, Codex CLI, authorized APIs - with executor discovery, capability routing, model/effort choice, usage-limit checks, file ownership and acceptance. Packaged as a plugin for Claude Code and Codex. Public repository, MIT.

## Run and test
- No install step: Python 3.10+ standard library only.
- Test (must be green before a push):
  `cd plugins/orchestration-router/skills/orchestration-router/scripts && python -B -m unittest test_plan_wave test_usage_scripts test_launch`
- Executor discovery (read-only, starts no model): `python -B discover.py` in the same folder.
- `launch.py start` is the only script that runs a model; a real `claude -p` / `codex exec` run is paid - ask first.
- Runtime: Python 3.10+ (not pinned in a file); no CI yet.

## Layout
- `plugins/orchestration-router/.claude-plugin/plugin.json`, `.codex-plugin/plugin.json` - plugin manifests; keep `version` and `description` in sync.
- `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json` - marketplace entries for Claude Code and Codex.
- `plugins/orchestration-router/skills/orchestration-router/` - the skill:
  - `SKILL.md` - the coordinator's procedure (YAML front matter + steps).
  - `references/` - executors, routing, usage limits, planner manifest, sources.
  - `assets/` - packet, handoff, ledger and wave templates.
  - `scripts/` - `discover.py`, `plan_wave.py`, `launch.py`, usage readers, and their `test_*.py`.
  - `agents/openai.yaml` - skill card for the Codex UI.

## Conventions
- `SKILL.md`, references, code, comments and commits: English. `README.md`: Russian with a short English summary.
- Commits: one short imperative/descriptive English subject, no Conventional Commits prefix (see `git log`).
- Paths inside the skill stay relative; scripts stay dependency-free and cross-platform (Windows and macOS/Linux).
- Work on a branch and merge through a PR.
- Scratch output stays outside the repository: `launch.py --run-dir`, test logs, experiments, extra worktrees and drafts go to the owner's separate work folder. The repo holds only working code and docs.
- The repo is public: no personal data, tokens, local paths of the owner, or private chat content.

## Approval in this project
- Push, PRs, releases/tags and version bumps need the user's explicit "да".
- Paid model runs (`launch.py start`, `claude -p`, `codex exec`) need the user's "да".
- Changes to global agent settings (e.g. the `statusLine` in `~/.claude/settings.json`) are the user's call.

## More
- Current state and next steps: `docs/STATUS.md`.
