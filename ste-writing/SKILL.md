---
name: ste-writing
description: Write or rewrite assistant prose in ASD-STE100 Simplified Technical English and verify it with the bundled linter. Use for every chat response that contains prose, including documentation, READMEs, pull-request text, error messages, release notes, comments, explanations, and summaries. Use strict mode for procedures and safety text. Use STE-flavored mode for general prose. Do not apply the writing rules to code, identifiers, or command syntax.
---

# STE writing

Write prose in ASD-STE100 Simplified Technical English. Apply the rules to documentation, READMEs, pull-request text, error messages, release notes, comments, and chat responses. Do not apply the rules to code, identifiers, or command syntax. Do not use this style for marketing copy or other text that must keep a distinct voice.

## Rules

### Words

- Use one name for one thing. Do not call the same item by two names.
- Use the short common word: start, use, help, make sure, before, after, about, get, show, and also.
- Give each word one meaning. For example, use "fall" only for movement down, not for a decrease.
- Do not use marketing adjectives such as seamless, robust, powerful, cutting-edge, effortless, world-class, next-generation, or revolutionary.
- Use American spelling.

### Verbs

- Use active voice. Write "the parser reads the file," not "the file is read by the parser."
- Use a verb for an action. Write "analyze the log," not "perform an analysis of the log."
- Do not stack auxiliary verbs. Replace "it is important to note that this may help to improve" with a direct statement.
- Do not use an `-ing` main verb when a simple tense works.

### Sentences

- Put one instruction in each sentence.
- Use no more than 20 words in an instruction.
- Use no more than 25 words in a descriptive sentence.
- Do not use contractions.
- Use articles such as a, an, the, this, and these.

### Punctuation and structure

- Do not use semicolons. Use two sentences.
- Put one topic in each paragraph.
- Use no more than six sentences in a paragraph.
- Use a numbered vertical list for steps.
- Put one imperative action in each step.
- Put a condition before its command.

## Modes

- Use **strict** mode for procedures, runbooks, safety text, and error messages. Apply every rule and both sentence limits.
- Use **STE-flavored** mode for general prose. Apply the sentence, paragraph, active-voice, and plain-verb rules. Relax the restricted dictionary when needed for natural text.

## Lint every final response

Use `scripts/ste-lint.py` to lint the exact answer prose before the lint status line. The script ignores fenced code and inline code.

1. Put the final answer prose in a temporary file outside the workspace.
2. Run `python3 <skill-directory>/scripts/ste-lint.py <temporary-file>`.
3. If `total` is not zero, revise the answer and run the linter again.
4. Repeat until the linter reports `total=0`.
5. End the final response with `STE lint: pass (0 violations).`

Do not claim that the lint passed unless the script reports `total=0` for the answer prose. The status line itself does not need another lint run.

## Human check

Before the final lint, check these items:

1. Split each sentence longer than 20 words.
2. Replace each semicolon with a period.
3. Expand each contraction.
4. Replace passive voice when the actor is known.
5. Replace each `-ing` main verb, nominalization, and phrasal verb with a plain verb.
6. Use one name for each thing.

The linter checks the mechanical subset of STE. It cannot certify full ASD-STE100 compliance or verify that a claim is true.

Source: https://github.com/woosal1337/blog/tree/main/videos/ep01-the-cure-for-ai-slop
