# Status

Updated: 2026-12-18, Claude

## Goal
Wind the project down: once its unique part (subscription quota readers) lives in agent-crew, archive this repository on GitHub.

## In progress
- Quota awareness is being moved into agent-crew: GredesCerber/agent-crew#196 (recognise a usage-limit exit in `crew worker`) and GredesCerber/agent-crew#197 (check remaining quota before claiming; ports the idea of `scripts/codex_usage.py`). Work there is done by the agent-crew chat. As of 2026-12-18: #196 claimed (in progress), #197 ready (not started).
- No feature work here.

## Done recently
- 2026-12-18 Reviewed the project's value against agent-crew, the owner's native subagent setup and the ecosystem; decided to archive (see Decisions).
- 2026-12-17 Added `AGENTS.md` and this file.
- 2026-10-30 Native Agent tool in Claude Code, ephemeral hosts, cloud sessions without quota data (PR #1, merged).

## Decisions
- 2026-12-18 - Archive this repository after GredesCerber/agent-crew#197 lands - its only unique parts are the quota readers (moving to agent-crew) and a few notes; `launch.py` duplicates agent-crew's headless adapters and the coordination steps duplicate native subagent setups. Archive, not delete: agent-crew#197 links to `codex_usage.py`, and archiving is reversible.
- 2026-12-18 - No agent-to-agent mailbox here - same-machine messaging already exists natively, cross-machine coordination is agent-crew's GitHub board.

## Next steps
1. Wait for GredesCerber/agent-crew#197 to merge.
2. The Codex image-generation recipe and the Codex model-refusal note (`references/executors.md`) move to a shared `codex-images` skill in the owner's agent-config, written by the chat that owns that setup, pending the owner's yes there. Then replace that section of `executors.md` with a one-line pointer. The Agent tool fork/worktree caveats are dropped (the fork behaviour is in the tool's own description; the worktree note matters only to agent-crew).
3. Add an "archived, see agent-crew" note at the top of `README.md`.
4. Archive the repository on GitHub (needs the owner's explicit yes at that moment).

Not planned any more: CI, a release, a trial `claude -p` run, new features.

## Open questions
- None.

## Gotchas
- README says a full `claude -p` run was never verified, while `references/executors.md` records a tiny read-only run of each engine on 2026-10-21; not worth fixing before archiving.
- The Codex usage log format is undocumented; `codex_usage.py` reports "not found" if it changes.
