# Prompt Enhancer — a Claude Agent Skill

Turn a lazy one-liner into a fully-specced prompt. `enhancer` is a [Claude Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) that rewrites rough, vague, or underspecified prompts into clear, well-structured prompts — and returns them wrapped in an **XML tag structure** that follows Anthropic's own [prompt engineering best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices).

You type what you want in plain language. The skill hands back a copy-pasteable prompt with the role, context, inputs, instructions, constraints, output format, and examples separated into their own tags — the arrangement models parse most reliably.

It's the meta-skill that makes every other skill work better: instead of hand-crafting the perfect prompt, you let the model do the prompt engineering for you.

## What it produces

Give it:

```text
/enhancer summarize this customer call and tell me what to do next
```

and it returns something like:

```text
<role>
You are a customer success analyst who turns raw calls into action-oriented briefings.
</role>

<context>
This summary will be pasted into the CRM and read by the account manager before their
next check-in. It needs to be skimmable in under a minute and lead directly to next steps.
</context>

<input>
<transcript>
{{CALL_TRANSCRIPT}}
</transcript>
</input>

<instructions>
1. Identify the customer's primary goal and any blockers.
2. Capture commitments made by either side, with owners and dates.
3. Note sentiment and any risk to the account.
4. Derive the next best actions for the account manager.
</instructions>

<constraints>
Keep the briefing under 200 words. Mark any unclear owner or date as "unconfirmed"
rather than guessing.
</constraints>

<output_format>
## Summary
...
## Commitments
- [Owner] — [what] — [by when]
## Risks
...
## Next actions
1. ...
</output_format>
```

…plus a short note on what changed and a list of the `{{PLACEHOLDERS}}` to fill in.

## Why XML tags

Anthropic recommends XML tags for any prompt that mixes several kinds of content — instructions, background, data, and format requirements. Wrapping each kind in its own descriptive tag keeps the model from confusing the data with the task, and lets you swap variable inputs in and out without touching the instructions. This skill applies that structure automatically. See [`references/xml-output-contract.md`](references/xml-output-contract.md) for the full tag reference.

## Install

### Claude Code

Personal skills live in `~/.claude/skills/`. Clone this repo into a folder named for the skill so the `/enhancer` command resolves:

```bash
git clone https://github.com/chenry-personal/cc-prompt-enhancer ~/.claude/skills/enhancer
```

Or install it for a single project instead of globally:

```bash
git clone https://github.com/chenry-personal/cc-prompt-enhancer .claude/skills/enhancer
```

Restart Claude Code (or start a new session) and invoke it with `/enhancer <your rough prompt>`. The slash command matches the `name` field in `SKILL.md`; renaming the folder doesn't change it — edit `name` if you want a different command.

### claude.ai

Zip the repo contents and upload it under **Settings → Capabilities → Skills** (available on Pro, Max, Team, and Enterprise plans with code execution enabled):

```bash
zip -r prompt-enhancer.zip SKILL.md references/
```

## How to use it

The skill triggers when you:

- run `/enhancer <prompt>` explicitly,
- paste a draft and ask to "improve", "rewrite", "optimize", or "tighten" it,
- say a prompt "isn't working" or that the model keeps misunderstanding it, or
- are about to send a complex instruction and want it sharpened first.

It rewrites the prompt and stops — it doesn't run it — so you get a reusable prompt, not a one-off answer. Ask it to run the enhanced prompt too if that's what you want.

## What's inside

```text
cc-prompt-enhancer/
├── SKILL.md                          # The skill: workflow + the XML output contract
├── references/
│   ├── xml-output-contract.md        # Every tag defined, with a worked template
│   ├── techniques.md                 # Anthropic technique catalogue, with "use when" notes
│   └── examples.md                   # Three complete rough-to-enhanced transformations
├── LICENSE
└── README.md
```

The skill uses [progressive disclosure](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work): only `SKILL.md`'s name and description sit in context at startup. The body loads when the skill triggers, and the `references/` files load only when the skill needs that depth — so the skill stays cheap until it's actually used.

## Design notes

The skill's own instructions practice what they preach: positive framing over prohibitions, motivation over bare rules, examples where format matters, and no ALL-CAPS ceremony. It's built to be lean, because over-prompting can make current models overtrigger and overthink.

Based on Anthropic's published guidance on [prompt engineering](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), [using XML tags](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/use-xml-tags), and [authoring Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices).

## License

MIT — see [LICENSE](LICENSE).
