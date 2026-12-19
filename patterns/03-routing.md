# 03 Routing

Classify it and send it to the right place.
A cheap classifier reads the input and sends it to a specialized prompt, or to a cheaper model when the job is easy.
One lane per class keeps every prompt sharp and the bill low.

## How it works
1. A cheap model (Haiku-class / light effort) classifies the request in one call.
2. Each class goes to its own prompt or model.
3. Easy inputs take the cheap path.

## Use it when
- the input types vary
- cost matters on easy work
- the classes are clearly separate

## Avoid it when
- every input follows one path
- the classes overlap a lot
- one prompt handles it all

## Good for
- Support triage (billing vs bug vs sales)
- Tiered answers (easy → light model, hard → full model)
- Moderation (route by risk level)
- Language (detect it and send to the right prompt)

## Golden rule
Let the cheap model pick the lane.
Spend the strong model only on the inputs that really need it, and log the class so you can tune the split later.

## Try this prompt
Classify: {billing, bug, sales, other}. One word only. Then send the request to the matching prompt or model.