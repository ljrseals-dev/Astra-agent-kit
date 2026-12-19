# 05 Orchestrator

One planner, many workers, one merge.
A strong model breaks the question into subtasks that can’t be known in advance and spawns one worker per angle, each in its own clean context window.
A synthesizer merges the summaries into a single answer.

## How it works
1. Strong model plans and splits the question.
2. Each worker gets one angle and its own window.
3. A synthesizer merges the summaries.

## Use it when
- subtasks can’t be known up front
- broad, open-ended research
- the angles are independent

## Avoid it when
- coding with shared state
- the token budget is tight
- one prompt would do

## Good for
- Deep research (many sources, one report)
- Market analysis (one worker per competitor)
- Audits (one worker per rule set)
- Literature review (split by topic and merge)

## Golden rule
Workers return summaries, not raw context.
Only the plan and the merge see everything, so every window stays small and cheap.

## Try this prompt
Split this into 3–5 angles. Spawn one worker per angle in its own window. Merge their summaries into one answer.