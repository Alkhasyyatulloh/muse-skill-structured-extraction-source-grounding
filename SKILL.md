---
name: muse-skill-structured-extraction-source-grounding
description: A structured extraction source grounding skill for Muse AI that extracts structured data from unstructured text with every field grounded in a quoted source span.
---

# Structured Extraction Source Grounding Skill for Muse AI

## Purpose

A structured extraction source grounding skill for Muse AI that extracts structured data from unstructured text with every field grounded in a quoted source span.

Use it when: You need a repeatable structured extraction source grounding workflow instead of improvising each time.

It produces: A complete structured extraction source grounding deliverable: define schema with types and allowed values; extract field by field with source quotes; mark missing/ambiguous fields honestly; validate types, ranges, and duplicates; spot-check sample against originals.

## Inputs to gather

- Text/documents to extract from
- Fields/schema needed
- Accuracy requirements
- Output format

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Define schema with types and allowed values

Do this concretely for the user's case: define schema with types and allowed values. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Extract field by field with source quotes

Do this concretely for the user's case: extract field by field with source quotes. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Mark missing/ambiguous fields honestly

Do this concretely for the user's case: mark missing/ambiguous fields honestly. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Validate types, ranges, and duplicates

Do this concretely for the user's case: validate types, ranges, and duplicates. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Spot-check sample against originals

Do this concretely for the user's case: spot-check sample against originals. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete structured extraction source grounding deliverable: define schema with types and allowed values; extract field by field with source quotes; mark missing/ambiguous fields honestly; validate types, ranges, and duplicates; spot-check sample against originals.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete structured extraction source grounding deliverable: define schema with types and allowed values; extract field by field with source quotes; mark missing/ambiguous fields honestly; validate types, ranges, and duplicates; spot-check sample against originals.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Never invent a field value without a source span.
- Keep quotes short and attributed.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Intermediate (Sedang) tier skill for Muse AI. It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
