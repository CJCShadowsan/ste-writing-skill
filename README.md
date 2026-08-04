# STE Writing Skill

Use this Codex skill to write clear technical prose with ASD-STE100 principles. The skill supports strict and STE-flavored modes.

The included linter checks the mechanical rules that often identify unclear AI text.

## Install

Ask Codex to run this request:

```text
$skill-installer install https://github.com/cjcshadowsan/ste-writing-skill/tree/main/ste-writing
```

## Use

Invoke `$ste-writing` when you draft or revise prose.

- Select strict mode for procedures, runbooks, safety notices, and error messages.
- Select STE-flavored mode for documentation, summaries, and general technical prose.

## Lint

Run the linter against a draft:

```bash
python3 ste-writing/scripts/ste-lint.py path/to/draft.md
```

A zero total means that the draft passed all mechanical checks.

## Contents

- `ste-writing/SKILL.md`: skill rules and workflow.
- `ste-writing/agents/openai.yaml`: Codex interface metadata.
- `ste-writing/scripts/ste-lint.py`: deterministic prose linter.

## Limits

This tool is not a certified ASD-STE100 checker. It checks a mechanical subset and does not verify factual accuracy.

## Source

This skill adapts files from [The cure for AI slop](https://github.com/woosal1337/blog/tree/main/videos/ep01-the-cure-for-ai-slop) by Ege Çelebi.

The MIT License covers the reused source files. This repository keeps the original copyright notice.
