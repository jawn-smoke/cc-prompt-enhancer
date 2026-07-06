# Prompt Engineering Technique Catalogue

The techniques an enhanced prompt draws on, each with a note on *when* to apply it. Distilled from Anthropic's prompt engineering best practices. Don't apply all of them to every prompt — pick the ones that address the specific weaknesses of the draft in front of you.

## Contents

- Be clear and direct
- Add context and motivation
- Use examples (multishot)
- Structure with XML tags
- Give the model a role
- Control the output format
- Ask for reasoning when it helps
- Encourage self-verification
- Handle long context well
- Keep it lean (what to avoid)

## Be clear and direct

Models perform best on explicit, specific instructions. Vague asks produce generic output. If the user wants "above and beyond" work, the prompt should say so rather than hope the model infers it.

**Use when:** almost always — this is the baseline. A useful test: could a new colleague with no context follow this prompt without asking questions? If not, tighten it.

**Move the draft from → to:**
- "Create a dashboard" → "Create an analytics dashboard. Include as many relevant features and interactions as possible; go beyond the basics."

## Add context and motivation

Explaining *why* a task matters, and how the output will be used, lets the model generalize sensibly to cases the instructions didn't cover. A stated reason usually beats an extra rule.

**Use when:** the task has a purpose the model can't see from the words alone, or when a rule seems arbitrary without its rationale.

**Example:**
- "Never use ellipses" → "Your response will be read aloud by a text-to-speech engine, so never use ellipses, which it can't pronounce."

## Use examples (multishot)

One to three well-chosen input/output pairs are the most reliable way to lock in format, tone, and structure. Make them relevant to the real use case and diverse enough that the model learns the pattern instead of copying incidental details. Wrap them in `<example>` tags inside an `<examples>` container.

**Use when:** output tone, style, or format consistency matters; the task is easy to show but wordy to describe; or previous attempts drifted in format.

## Structure with XML tags

Wrapping each kind of content in a descriptive tag (`<context>`, `<instructions>`, `<input>`, `<output_format>`) prevents the model from confusing the data with the task. Use consistent tag names and nest only where there's a natural hierarchy.

**Use when:** the prompt has more than one distinct part — which is nearly any prompt worth enhancing. This is the backbone of the output contract; see `xml-output-contract.md`.

## Give the model a role

A sentence of role in the prompt focuses tone and judgement ("You are a meticulous copy editor…"). Even one line shifts behaviour.

**Use when:** the task benefits from a specific expertise or voice. Skip it for neutral, mechanical tasks where a persona adds nothing.

## Control the output format

Three levers, in rough order of strength:
1. Tell the model what to do instead of what not to do ("write in flowing prose" beats "no markdown").
2. Use an XML format indicator or a `<output_format>` template showing the exact shape.
3. Match the prompt's own style to the desired output — a prompt written in clean prose tends to elicit clean prose.

**Use when:** the output needs a predictable shape — reports, data structures, classifications, anything that will be parsed or reused.

## Ask for reasoning when it helps

For analysis, math, planning, or multi-constraint writing, instruct the model to reason first and answer second, using separated tags: "Think through it in `<thinking>` tags, then answer in `<answer>` tags." This improves accuracy and keeps scratch work out of the final output.

**Use when:** the task genuinely requires multi-step reasoning. Don't add it to simple lookups or short generations, where it just adds latency. Note that some current models are sensitive to the word "think"; "reason through" or "work through" are good alternatives.

## Encourage self-verification

Appending a check — "Before finishing, verify your answer against the constraints above" — reliably catches errors, especially in code and math.

**Use when:** correctness is critical and objectively checkable.

## Handle long context well

When the prompt includes large documents (20k+ tokens of input):
- Put the long data near the **top**, above the instructions and question.
- Wrap each document in `<document>` tags with `<source>` and `<document_content>` subtags.
- Ask the model to quote the relevant passages first (into `<quotes>` tags) before answering, to cut through noise.

**Use when:** the prompt operates over big documents or many sources.

## Keep it lean (what to avoid)

Enhancement means sharpening, not inflating. Watch for these failure modes:

- **Over-prompting.** Stacks of ALL-CAPS MUSTs and NEVERs can make current models overtrigger or overthink. Calm, specific instructions work better; explain the reason instead of shouting the rule.
- **Over-engineering.** Don't bolt on features, sections, or constraints the user didn't ask for. Match the structure to the task's real complexity.
- **Scope creep.** Enhance the prompt the user wrote. Don't silently expand it into a larger or different task.
- **Redundant tags.** Tags earn their place by separating genuinely distinct content. Empty ceremony hurts readability.

The goal is a prompt that a competent stranger — or a model — could follow on the first read without confusion, and no longer than it needs to be.
