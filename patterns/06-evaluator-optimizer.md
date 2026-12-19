# 06 Evaluator-optimizer

Generate, critique, fix, repeat.
A generator writes a draft, a stronger model scores it against a clear bar, and the draft gets fixed and rescored until it passes or hits the round limit.
The quality one pass can’t reach, a loop can.

## How it works
1. The generator writes a draft.
2. The evaluator reviews it against explicit criteria.
3. Fail, feedback, regenerate, review again.

## Use it when
- there’s a clear quality bar
- the output improves with critique
- the cost is worth it

## Avoid it when
- there’s no measurable bar
- one pass is enough
- there’s no time to spare

## Good for
- Code review (write, score, fix)
- Text polishing (a bar for tone and accuracy)
- Translation (back-translate to check)
- Data cleaning (validate and report)

## Golden rule
The loop needs a stop condition and a round limit, or it never ends.
Score with explicit criteria, never by eye.

## Try this prompt
Write it. Score it from 1 to 5 on accuracy and clarity. If it’s under 5, list the fixes and rewrite. Stop when it passes or after 3 rounds.