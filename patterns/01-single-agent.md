# 01 Single agent

One model, a few tools, and a complete system prompt handle the request on their own.
The model plans the steps and picks the tools.
Anthropic’s advice: start here and add agents only when a single prompt can no longer handle the job.

## How it works
1. A prompt defines the task, the rules, and the tools.
2. The model loops: think, act, observe.
3. It stops at a final answer or a step limit.

## Use it when
- the task needs few tools
- the job is clear and bounded
- steps are decided on the fly

## Avoid it when
- the steps never change order
- the input types vary a lot
- you need several specialists

## Good for
- Support agent (looks up an order and replies)
- Data questions (turns a question into SQL)
- Research assistant (calls two APIs and summarizes)
- Route planner (replans after every step)

## Golden rule
Return tool results to the model as tool output, not as a new user turn.
Shape the answer with a schema and keep the loop bounded.

## Try this prompt
You are a support agent. Tools: get_order, refund. Think, act, observe. Stop when you have an answer or at 8 steps.