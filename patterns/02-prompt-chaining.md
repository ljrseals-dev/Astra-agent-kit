# 02 Prompt chaining

A fixed pipeline, one call per stage.
Specialized steps run in a fixed, linear order; each step’s output is the next one’s input.
No model decides the order: the pipeline is yours.
A check between stages catches errors before they pile up.

## How it works
1. Each stage does one job and returns structured output (JSON preferred).
2. A check between stages catches errors.
3. The last stage writes the result.

## Use it when
- the steps never change order
- each stage has clear I/O
- quality matters more than latency

## Avoid it when
- some inputs skip stages
- it’s a single-call task
- the path depends on the input

## Good for
- Document ETL (extract, clean, load)
- Content (transcribe → summarize → translate)
- Compliance checks that always run in the same order
- Reports (fetch data → validate → write)

## Golden rule
If the order is fixed, put it in code.
Don’t make the model replan on every run; spend tokens on the work, not on deciding the path again.

## Try this prompt
Stage 1: extract the fields as JSON.
Stage 2: validate.
Stage 3: write the report with the validated fields.