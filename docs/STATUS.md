# Status

Updated: 2026-12-17, Claude

## Goal
Keep the skill reliable for real use across Claude Code and Codex, and decide whether it should gain an agent-to-agent messaging channel.

## In progress
- No implementation work in progress and no open issues.

## Done recently
- 2026-10-30 Native Agent tool in Claude Code, ephemeral hosts, cloud sessions without quota data (PR #1, merged).
- 2026-10-23 `launch.py`: UTF-8 output and a `wait` command.
- 2026-12-17 Added `AGENTS.md` and this file.

## Decisions
- None recorded yet.

## Next steps
1. Add CI: GitHub Actions running the unit tests on Windows/Linux/macOS with a pinned Python, plus a check that both `plugin.json` files and both marketplace files parse, and that every `version` field among them agrees (`.agents/plugins/marketplace.json` currently has no `version` field, so it is only checked for valid JSON).
2. README: the "Проверка" section omits `test_launch`; the file table omits `launch.py` and its `wait` command.
3. One cheap, approved trial run of `claude -p` by the recipe, and record the result in README "Ограничения".
4. Add a fixture test for `codex_usage.py` against a recent Codex log sample (the log format is undocumented).
5. Release: version bump, CHANGELOG, tag.

## Open questions
- Agent-to-agent messaging: same-machine channels already exist (Claude Code cross-session messaging, mcp_agent_mail_rust); cross-machine coordination is agent-crew's GitHub board. Should this skill use agent-crew as its task board (`crew task next` / `crew pr open`), should agent-crew gain a fast channel, or should this skill get its own mailbox layer? Recommendation so far: avoid a second coordination system beside agent-crew.

## Gotchas
- `codex mcp-server` may be deprecated in favour of Codex App Server (seen in non-English docs, unconfirmed) - check before relying on it in `references/executors.md`.
- The Codex usage log format can change without notice; `codex_usage.py` then reports "not found".
