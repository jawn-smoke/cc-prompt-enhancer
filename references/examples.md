# Worked Examples

Three complete rough-to-enhanced transformations. Each shows the raw prompt, the enhanced XML-tagged version, and a short note on the reasoning. Use these to calibrate how much structure a given prompt actually needs — the amount of tagging scales with the task, and none of these use every available tag.

## Example 1 — Simple generation

A short creative task doesn't need heavy machinery. A little context, a clear format, and constraints are enough.

**Rough:**

```text
write a product description for my new water bottle
```

**Enhanced:**

```text
<context>
This description will appear on the product page of a direct-to-consumer online store.
Its job is to make a browsing shopper want to buy, so it should be concrete and
benefit-led rather than a spec dump.
</context>

<input>
Product details:
- Name: {{PRODUCT_NAME}}
- Key features: {{KEY_FEATURES}}
- Price point / positioning: {{POSITIONING}}
</input>

<instructions>
Write a product description that leads with the main benefit, weaves in the key
features as reasons to believe, and closes with a light call to action.
</instructions>

<constraints>
Keep it to 60-90 words in a warm, confident voice. Lead with a benefit, not the
product name. Avoid clichés like "game-changer" and "revolutionary."
</constraints>

<output_format>
A single paragraph of flowing prose, followed by three short bullet-point highlights.
</output_format>
```

**Placeholders:** `{{PRODUCT_NAME}}`, `{{KEY_FEATURES}}`, `{{POSITIONING}}`

**Why:** No role is needed for a marketing blurb, and no examples — the format is simple enough to specify directly. The enhancement's real work is supplying purpose, a word budget, a voice, and a fixed shape.

## Example 2 — Structured extraction (examples earn their place)

When the output must be consistent and machine-usable, examples and an explicit schema do the heavy lifting.

**Rough:**

```text
pull the action items out of these meeting notes
```

**Enhanced:**

```text
<role>
You are an assistant that extracts structured action items from messy meeting notes
with high precision.
</role>

<context>
The extracted items feed directly into a task tracker, so the output must be valid,
consistent, and contain only real commitments — not general discussion.
</context>

<input>
<meeting_notes>
{{MEETING_NOTES}}
</meeting_notes>
</input>

<instructions>
1. Identify every explicit action item — a task someone committed to doing.
2. For each, capture the owner, the task, and any due date mentioned.
3. Ignore general discussion, opinions, and decisions that carry no follow-up task.
</instructions>

<constraints>
Include an item only if there is a clear owner or a clearly implied one. If no due
date is stated, use "none". Do not invent tasks that were merely discussed.
</constraints>

<output_format>
Return a JSON array. Each element:
{"owner": "name", "task": "what they will do", "due": "date or none"}
Return [] if there are no action items.
</output_format>

<examples>
<example>
<input>Priya said she'd send the revised budget by Friday. We talked about maybe
redesigning the logo at some point.</input>
<output>[{"owner": "Priya", "task": "Send the revised budget", "due": "Friday"}]</output>
</example>
<example>
<input>Everyone agreed the launch went well. No one was assigned anything.</input>
<output>[]</output>
</example>
</examples>
```

**Placeholders:** `{{MEETING_NOTES}}`

**Why:** The two examples pin down the exact judgement call — real commitment versus loose discussion — far more precisely than a rule could. The second example deliberately shows the empty case, so the model doesn't manufacture tasks to look useful.

## Example 3 — Reasoning-heavy analysis (add a thinking directive)

For a task with real analysis, separate the reasoning from the deliverable and ask the model to ground its answer.

**Rough:**

```text
look at this churn data and tell me why customers are leaving
```

**Enhanced:**

```text
<role>
You are a product analyst who finds the real drivers behind customer churn and
translates them into decisions a product team can act on.
</role>

<context>
This analysis will guide next quarter's retention roadmap, so the priority is
identifying the few drivers that matter most and backing each claim with evidence
from the data — not listing every possible factor.
</context>

<input>
<churn_data>
{{CHURN_DATASET}}
</churn_data>
<supporting_context>
{{PRODUCT_CONTEXT}}
</supporting_context>
</input>

<instructions>
1. Examine the data for patterns that distinguish churned customers from retained ones.
2. Form two or three candidate hypotheses for the primary churn drivers.
3. Test each hypothesis against the data and note where the evidence is strong or weak.
4. Recommend the highest-leverage actions to reduce churn.
</instructions>

<constraints>
Ground every claim in a specific figure or pattern from the data. Distinguish
correlation from likely causation. If the data can't support a conclusion, say so
rather than speculating.
</constraints>

<output_format>
First, work through your analysis in <thinking> tags. Then provide your answer in
<answer> tags with this structure:

## Top churn drivers
1. [driver] — [supporting evidence from the data]

## Recommended actions
1. [action] — [which driver it addresses]

## Confidence and gaps
[what the data supports well, and what it can't yet tell us]
</answer>
</constraints>
```

**Placeholders:** `{{CHURN_DATASET}}`, `{{PRODUCT_CONTEXT}}`

**Why:** The `<thinking>`/`<answer>` split lets the model reason freely without cluttering the deliverable, and the "ground every claim" constraint plus a "confidence and gaps" section push it toward honest, evidence-based analysis instead of a confident-sounding guess.
