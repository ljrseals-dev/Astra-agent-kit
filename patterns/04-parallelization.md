# 04 Parallelization

Split, run at once, merge once.
Independent subtasks run at the same time, not one after another.
A final step merges their outputs, or the same task runs several times and the answers vote.
Latency goes down; the token bill goes up.

## How it works
1. Split into parts that don’t depend on each other.
2. Run every part at once.
3. Merge, or run 3 times and vote.

## Use it when
- the parts are independent
- latency matters
- voting improves accuracy

## Avoid it when
- steps depend on earlier results
- the token budget is tight
- the parts share state

## Good for
- PR review (security, style and tests at once)
- Fan-out search (many sources, one merge)
- Guardrails (answer and check in parallel)
- Self-consistency (run N times and vote)

## Golden rule
If the parts don’t need each other, never run them in series.
Cap the fan-out so an uncontrolled split doesn’t blow up your token budget.

## Try this prompt
Review this PR for security, style and tests. Three calls, in parallel. Merge the findings into one report.