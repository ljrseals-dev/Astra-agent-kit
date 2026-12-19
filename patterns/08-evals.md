# 08 Evals

Score every change. Keep what wins.
You can’t improve what you don’t measure.
Every change to the harness or the prompt gets scored on success, tokens and turns against a fixed set of real tasks, and only the changes that raise the score stay.

## How it works
1. Build a small eval set from real tasks with known answers.
2. Run it before and after every change.
3. Keep the change only if the score goes up.

## Use it when
- you ship changes often
- regressions are expensive
- the system is in production

## Avoid it when
- a throwaway script
- there’s no repeatable task
- it’s a one-off project

## Good for
- Prompt tuning (A/B on the same set)
- Harness changes (watch tokens and turns)
- Model swaps (compare on real tasks)
- Regression gate (block drops in CI)

## Golden rule
Log every run so you can replay a failure.
Keep what scores best, drop the rest, and never trust a single run.

## Try this prompt
Run my 20-task eval set before and after this change. Report success, tokens and turns. Keep the change only if the score goes up.