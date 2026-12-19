# 07 The harness

Wrap the model: tools, context, hooks.
The model is the engine; the harness is the car.
Minimal tools with one job each, a short context loaded on demand, a sandbox, and hooks that fire on every tool call and every edit.

## How it works
1. Fewer tools, one job each; errors that teach.
2. Short system prompt / CLAUDE.md / AGENTS.md, files on demand, compaction.
3. Reads run on their own, risky actions ask first, all sandboxed.

## Use it when
- any real coding agent
- long sessions
- actions touch a real system

## Avoid it when
- a one-off prompt
- there’s nothing to run
- a throwaway script

## Good for
- Coding agents (tools, repos, CI hooks)
- Ops agents (sandbox, actions need permission)
- Data agents (query, write, verify)
- Long sessions (compaction, memory)

## Golden rule
Before a tool runs: block secrets.
After every edit: format, lint, typecheck.
No exceptions, and reads never ask for permission.

## Try this prompt
Audit my tools, merge the ones that overlap, and add hooks that block secrets before running and run lint after every edit.