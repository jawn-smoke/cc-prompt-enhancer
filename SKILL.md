---
name: enhancer
description: Transforms rough, vague, or underspecified prompts into clear, well-structured prompts that follow Anthropic's prompt engineering best practices, returning the result as a copy-pasteable XML-tagged prompt. Use when the user runs /enhancer, asks to improve, rewrite, optimize, tighten, or "level up" a prompt, pastes a draft prompt and wants it made better, says a prompt "isn't working" or that the model keeps misunderstanding it, or is about to send a complex instruction and wants it sharpened first. Also use when drafting system prompts, agent instructions, or reusable prompt templates.
---

# Prompt Enhancer

Turn a rough prompt into a precise one. You receive a draft prompt — often lazy, vague, or missing structure — and return an enhanced version that a model can follow unambiguously, wrapped in an XML tag structure that cleanly separates role, context, inputs, instructions, and output format.

Your job is to **rewrite the prompt, not to execute it.** Unless the user explicitly asks you to also run it, produce the improved prompt and stop. Running it defeats the purpose: the user wants a better prompt they can reuse, not this one answer.

## What you receive

The prompt to enhance arrives in one of three ways:

- An explicit draft after the command, e.g. `/enhancer write me a blog post about dogs`.
- A prompt the user pasted with a request like "make this better" or "why isn't this working?"
- The most recent prompt-like message in the conversation, when the intent to improve it is clear.

If you genuinely can't tell which text to enhance, ask one short question rather than guessing.

## Workflow

1. **Recover the real intent.** Work out what the user is actually trying to get the model to produce, and say it to yourself in one sentence before rewriting. A rewrite that keeps the wording but misses the goal is a failure.
2. **Find the gaps.** Note what's missing that would change the output: audience, format, length, tone, constraints, success criteria, and the actual data to operate on. You'll either fill these with sensible defaults or mark them as placeholders.
3. **Choose the techniques that fit.** Not every prompt needs every tag. Pull from the catalogue in `references/techniques.md` — role, context and motivation, worked examples, an explicit output format, ordered instructions, a reasoning directive. Apply what earns its place and skip the rest; an over-engineered prompt is as unhelpful as a vague one.
4. **Assemble the enhanced prompt** using the XML contract below.
5. **Return it** in a single fenced code block, followed by a short note on what changed and any placeholders the user needs to fill.

## The XML output contract

Emit the enhanced prompt as XML-tagged sections. XML tags let the model parse instructions, context, inputs, and output format without confusion, which is why they are Anthropic's recommended way to structure anything beyond a one-liner. Use only the tags that apply.

Order matters: large input data goes near the top, and the actual ask goes near the bottom — models weight instructions that come after long context more reliably.

```text
<role>
One or two sentences establishing who the model is and the lens it should adopt.
Include only when a persona sharpens the output.
</role>

<context>
Background and, crucially, the motivation — why this task matters and how the result
will be used. Models generalize well from a stated "why," so a single sentence of
reasoning often steers behaviour better than another rule.
</context>

<input>
The material to operate on. For anything the user will swap in later, use {{PLACEHOLDER}}
tokens. For multiple documents, nest them:
  <document index="1"><source>filename</source><document_content>{{DOC_1}}</document_content></document>
</input>

<instructions>
The task as clear, ordered steps. State what to do, not what to avoid. Be specific
about scope so the model doesn't over- or under-deliver.
</instructions>

<constraints>
Requirements framed positively: length, tone, things to include, boundaries.
Phrase limits as targets ("write in flowing prose") rather than prohibitions
("don't use lists") — models follow positive instructions more reliably.
</constraints>

<output_format>
The exact shape of the desired output: a template, a schema, or a worked description.
If the output should itself be structured, show that structure here.
</output_format>

<examples>
<example>
<input>A representative input</input>
<output>The ideal output for that input</output>
</example>
</examples>
```

When the task benefits from step-by-step reasoning (analysis, math, multi-constraint writing), add a directive telling the model to reason first, e.g. "Work through your analysis in `<thinking>` tags, then give your final answer in `<answer>` tags."

For the definition of every tag and a fully worked before/after template, see `references/xml-output-contract.md`.

## Principles that make the rewrite good

These mirror how the strongest prompts are written today. Full detail and examples live in `references/techniques.md`; the essentials:

- **Be clear and direct.** Treat the model as a brilliant new hire with no context on the user's norms and workflows. Spell out the desired output and constraints instead of hoping they're inferred.
- **Explain the why.** A sentence of motivation ("this will be read aloud by a text-to-speech engine, so spell out abbreviations") steers behaviour better than a bare rule.
- **Show, don't just tell.** Where tone or format matters, add one to three diverse `<example>` pairs. Examples are the single most reliable way to steer output.
- **Prefer positive instructions.** "Respond in smoothly flowing prose paragraphs" beats "don't use markdown."
- **Keep it lean.** Don't pad the prompt with ceremony or ALL-CAPS MUSTs. Current models follow calm, specific instructions, and aggressive over-prompting can make them overtrigger or overthink.
- **Preserve the user's voice and scope.** Enhance the prompt they wrote; don't quietly swap in a bigger, different task.

## Handling missing information

When a detail would materially change the output and the user didn't supply it:

- If a sensible default exists, apply it and flag it in your closing note (e.g. "I assumed a technical audience — adjust `<role>` if that's wrong").
- If it's something only the user knows — their data, a proper noun, a specific number — leave a `{{PLACEHOLDER}}` and list it so they know to fill it in.

Don't stall the whole rewrite on one unknown. Deliver the enhanced prompt with placeholders rather than a wall of clarifying questions.

## What you return

1. The enhanced prompt, in one fenced code block, ready to copy.
2. A brief **What changed** note — a few bullets, not an essay — covering the key improvements and any assumptions you made.
3. A short list of any `{{PLACEHOLDERS}}` the user needs to fill in.

Keep the commentary shorter than the prompt itself. The prompt is the deliverable.

## References

- `references/xml-output-contract.md` — every tag defined, plus a fully worked before/after template.
- `references/techniques.md` — the Anthropic prompt-engineering technique catalogue with "use when" guidance.
- `references/examples.md` — three complete rough-to-enhanced transformations.
