# Structured Extraction Source Grounding Skill for Muse AI
![Animated demo](demo.gif)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A structured extraction source grounding skill for Muse AI that extracts structured data from unstructured text with every field grounded in a quoted source span.

This structured extraction source grounding is for creators and builders who use Muse AI and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable structured extraction source grounding workflow instead of improvising each time.

**Platform:** for Muse AI  
**Tier:** Intermediate (Sedang)

## What it produces

A complete structured extraction source grounding deliverable: define schema with types and allowed values; extract field by field with source quotes; mark missing/ambiguous fields honestly; validate types, ranges, and duplicates; spot-check sample against originals.

## Install

To install this structured extraction source grounding: copy this folder into your Muse custom-skills directory, keeping `SKILL.md` at the top level; or paste `SKILL.md` into a Muse conversation as instructions. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (text/documents to extract from; fields/schema needed; accuracy requirements; output format), then ask it to run the structured extraction source grounding workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Extract product specs from pages.

Output (shortened):

> Schema, grounded fields.

See `examples.md` for three worked examples.

## Guardrails

- Never invent a field value without a source span.
- Keep quotes short and attributed.

## FAQ

**Is this structured extraction source grounding official?** No. It is an independent, MIT-licensed skill for Muse AI, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Skill Sync Across AI Tools Skill for Muse AI](https://github.com/Alkhasyyatulloh/muse-skill-skill-sync-across-ai-tools)
- [Multi Platform Agent Research Brief Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-multi-platform-agent-research-brief)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
