# Status

Updated: 2026-12-23, Claude

## Goal
Wind the project down: once its unique part (subscription quota readers) lives in agent-crew, archive this repository on GitHub.

## In progress
- Nothing. GredesCerber/agent-crew#196 and GredesCerber/agent-crew#197 are done, so the repository is archived (owner's decision, 2026-12-23).

## Done recently
- 2026-12-18 Reviewed the project's value against agent-crew, the owner's native subagent setup and the ecosystem; decided to archive (see Decisions).
- 2026-12-17 Added `AGENTS.md` and this file.
- 2026-10-30 Native Agent tool in Claude Code, ephemeral hosts, cloud sessions without quota data (PR #1, merged).

## Decisions
- 2026-12-18 - Archive this repository after GredesCerber/agent-crew#197 lands - its only unique parts are the quota readers (moving to agent-crew) and a few notes; `launch.py` duplicates agent-crew's headless adapters and the coordination steps duplicate native subagent setups. Archive, not delete: agent-crew#197 links to `codex_usage.py`, and archiving is reversible.
- 2026-12-18 - No agent-to-agent mailbox here - same-machine messaging already exists natively, cross-machine coordination is agent-crew's GitHub board.

## Next steps

None: the project is archived.

Not planned any more: CI, a release, a trial `claude -p` run, new features.

## Open questions
- None.

## Gotchas
- README says a full `claude -p` run was never verified, while `references/executors.md` records a tiny read-only run of each engine on 2026-10-21; not worth fixing before archiving.
- The Codex usage log format is undocumented; `codex_usage.py` reports "not found" if it changes.
