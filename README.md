# claude-code-lean

A short `CLAUDE.md` template for Claude Code, checked against the official docs, with the reason for each section.

**Not benchmarked.** I have not measured how many tokens this saves, so I make no savings claim. "Checked" means each section follows, or is adapted from, documented guidance as of 26 December 2026.

## Use it

1. Copy [`CLAUDE.md`](CLAUDE.md) into your project's root folder. If you already have one, merge by hand. If you use `AGENTS.md`, see the [memory docs][memory] first, because adding a `CLAUDE.md` can change whether it loads.
2. Replace every `<placeholder>` and delete the lines you don't need. The commands and project knowledge matter most.
3. Start a new session and run `/context all` to confirm the file loaded.

Before adding a line, ask: could Claude find this in the code, and would it actually look? If both are yes, leave it out.

## Why each part is there

| Section | Reason | Source |
|---|---|---|
| Commands | Claude can check its work without searching for the right command | [Best practices][best] |
| Project knowledge | Covers what the code doesn't show | [Best practices][best] |
| Test as you go, show evidence | Finds mistakes early, before they become rework | Adapted from [costs][costs] and [best practices][best] |
| Stop after two failed fixes | Repeated failed attempts fill the context | Adapted from [best practices][best], where the advice is for the user |
| Suggest `/clear` | Old context is re-sent with every message | Adapted from [costs][costs] |
| Compact instructions | Guides what is kept when a conversation is summarized | [Costs][costs] |

## What a `CLAUDE.md` can't do

It is guidance, not enforcement. These usually matter as much or more:

- Run `/clear` between unrelated tasks.
- Write specific prompts that name the file, the symptom and what "fixed" looks like.
- Choose the model at the start, because switching mid-session means re-reading the conversation without the cache.
- Disable MCP servers you don't use.
- Use [hooks][hooks] for rules that must always apply.

To see whether it helps you, compare `/usage` on similar tasks with and without the file.

[memory]: https://code.claude.com/docs/en/memory
[best]: https://code.claude.com/docs/en/best-practices
[costs]: https://code.claude.com/docs/en/costs
[hooks]: https://code.claude.com/docs/en/hooks-guide

---

Unofficial. Not affiliated with Anthropic.
