# XML Output Contract

The enhanced prompt is delivered as XML-tagged sections so the target model can tell instructions, context, inputs, and output requirements apart. This file defines every tag and shows a complete before/after transformation.

## Contents

- Why XML tags
- Tag reference (role, context, input, instructions, constraints, output_format, examples, thinking)
- Ordering rules
- Placeholder convention
- Worked template (rough prompt to enhanced prompt)

## Why XML tags

XML tags reduce misinterpretation when a prompt mixes several kinds of content — instructions, background, the data to act on, and format requirements. Wrapping each kind in its own descriptive tag lets the model attend to the right part at the right time, and lets the user swap variable data in and out without disturbing the instructions. This is Anthropic's recommended structuring technique for any prompt beyond a single sentence.

Two rules keep it effective:

1. **Use consistent, descriptive tag names.** `<instructions>` and `<context>` communicate; `<section1>` does not.
2. **Only tag what benefits from separation.** A three-word prompt does not need eight tags. Reach for structure when the prompt has genuinely distinct parts.

## Tag reference

### `<role>`
Establishes who the model is and the perspective it should take. One or two sentences. Include only when a persona measurably sharpens the output (a security reviewer, a copy editor, a patient teacher). Omit for neutral tasks.

### `<context>`
Background the model needs, and — most importantly — the motivation behind the task: why it matters and how the output will be used. A stated "why" lets the model generalize to situations the instructions didn't anticipate, and usually outperforms adding another explicit rule.

### `<input>`
The material the model operates on. Use `{{PLACEHOLDER}}` tokens for anything the user will fill in per run. When there are multiple sources, nest documents and put them near the top of the prompt:

```text
<input>
  <document index="1">
    <source>q3_report.pdf</source>
    <document_content>{{Q3_REPORT}}</document_content>
  </document>
  <document index="2">
    <source>q4_forecast.xlsx</source>
    <document_content>{{Q4_FORECAST}}</document_content>
  </document>
</input>
```

For long inputs, you can also ask the model to ground its answer by first quoting the relevant parts (e.g. "Pull the relevant lines into `<quotes>` tags before answering"). This cuts through noise in large documents.

### `<instructions>`
The task itself, as clear and, where order matters, numbered steps. State what to do rather than what to avoid, and be explicit about scope so the model neither pads nor truncates.

### `<constraints>`
Requirements and boundaries — length, tone, must-include items, things to leave out — phrased as positive targets. "Keep each section to two short paragraphs" reads better than "don't write too much."

### `<output_format>`
The exact shape of the desired result: a fill-in template, a schema, or a precise description. If the output should itself be structured (JSON, a report skeleton, tagged sections), show that structure here so the model can mirror it.

### `<examples>`
One to three input/output pairs wrapped in `<example>` tags inside an `<examples>` container. Make them relevant to the real use case and diverse enough that the model learns the pattern rather than copying surface details. Examples are the most reliable steering tool available; include them whenever tone, style, or format consistency matters.

### `<thinking>` directive
Not a wrapper you fill in, but an instruction you add when the task rewards step-by-step reasoning: "Reason through the problem in `<thinking>` tags, then give your answer in `<answer>` tags." This separates scratch work from the deliverable and improves accuracy on analysis, math, and multi-constraint tasks. Skip it for simple retrieval or short generation.

## Ordering rules

Place sections in this order, top to bottom:

1. `<role>`
2. `<context>`
3. `<input>` / `<document>` blocks — long data goes near the top
4. `<instructions>`
5. `<constraints>`
6. `<output_format>`
7. `<examples>`
8. thinking / answer directive (as a trailing instruction)

The principle behind the ordering: large reference material sits at the top, and the actual ask sits near the bottom, because models act most reliably on instructions that follow the context they depend on.

## Placeholder convention

Use `{{DOUBLE_CURLY}}` tokens, in uppercase with underscores, for every value the user supplies per run: `{{TRANSCRIPT}}`, `{{TARGET_AUDIENCE}}`, `{{WORD_COUNT}}`. Always list the placeholders you introduced back to the user so nothing is left unfilled by accident.

## Worked template

**Rough prompt the user typed:**

```text
summarize this customer call and tell me what to do next
```

**Enhanced prompt:**

```text
<role>
You are a customer success analyst who turns raw sales and support calls into
crisp, action-oriented briefings for account managers.
</role>

<context>
This summary will be pasted into the account's CRM record and read by the account
manager before their next check-in. It needs to be skimmable in under a minute and
lead directly to next steps, so accuracy on commitments and dates matters more than
covering every detail.
</context>

<input>
<transcript>
{{CALL_TRANSCRIPT}}
</transcript>
</input>

<instructions>
1. Read the transcript and identify the customer's primary goal and any blockers.
2. Capture concrete commitments made by either side, with owners and dates.
3. Note sentiment and any risk to the account (churn signals, unmet expectations).
4. Derive the next best actions for the account manager.
</instructions>

<constraints>
Keep the whole briefing under 200 words. Attribute each commitment to a named owner.
If a date or owner is unclear from the transcript, mark it as "unconfirmed" rather
than guessing.
</constraints>

<output_format>
## Summary
[2-3 sentences: goal, current state, sentiment]

## Commitments
- [Owner] — [what] — [by when]

## Risks
- [risk and why it matters]

## Next actions
1. [specific, assignable action]
</output_format>
```

**Placeholders to fill:** `{{CALL_TRANSCRIPT}}`

Note what the enhancement added that the original lacked: a role, the reason the summary exists, a bounded length, explicit handling of missing data, and a fixed output shape the model can reproduce every time.
