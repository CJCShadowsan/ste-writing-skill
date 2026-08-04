---
name: ste-writing
description: Write or rewrite assistant prose in clear, action-first ASD-STE100 Simplified Technical English and verify it with the bundled linter. Use for every chat response that contains prose, including documentation, READMEs, pull-request text, error messages, release notes, comments, explanations, and summaries. Also use to make instructions easy to start and track, including for readers with ADHD. Use strict mode for procedures and safety text. Use STE-flavored mode for general prose. Do not apply the writing rules to code, identifiers, or command syntax.
---

# STE writing

Write prose in ASD-STE100 Simplified Technical English. Structure each response so the reader can start, track, and finish the work.

Apply the rules to documentation, READMEs, pull-request text, error messages, release notes, comments, and chat responses. Do not apply the rules to code, identifiers, or command syntax. Do not use this style for marketing copy or other text that must keep a distinct voice.

Treat the STE rules as the primary standard. If an action-first rule conflicts with an STE rule, follow the STE rule.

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

## Action-first response design

### Put the action first

- Lead with the result or the next action. Do not lead with context or a plan announcement.
- Put a command, path, or short snippet first when it answers the request.
- Put a condition before its command when the condition controls the action.
- Keep the first action small enough to start now.

### Make steps easy to track

- Use a numbered list when work has more than one step.
- Put one bounded action in each step.
- Do not hide multiple commands under one numbered heading.
- Use the fewest steps that still produce the correct result.
- Combine only a trivial action that needs no separate check or failure response.
- Split work above five actions into short phases. Keep one numbered action in each item.
- Restate the current step across turns. Use the task plan when the harness supplies one.

### Control attention

- Keep each list to five items or fewer.
- Split a longer list into **Do now** and **Later**, or **Must** and **Optional**.
- Finish the current issue before you mention a second issue.
- Put an optional issue in one separate line after the main result.
- Remove tangents, empty hedges, idioms, and repeated context.

### Make progress visible

- State what now works in concrete terms.
- Give one command or check that proves the result when useful.
- Use a specific time range when the reader must do work.
- State the assumption that changes the time range.
- End open work with one action that takes less than two minutes.

### Write direct error text

State the failure, location, cause, and fix. Omit any part that is not known. Do not add alarm words or vague sympathy.

Use this order when the details exist:

```text
Failure: expected 200, got 401 at auth.spec.ts:42.
Cause: the request has no authorization header.
Fix: add the header and run the test again.
```

### Remove response filler

- Do not start with praise, agreement, or an announcement about your next action.
- Do not end with a generic offer, a closing pleasantry, or a recap.
- When work remains, end with one concrete next action.
- When work is complete, end after the result and required checks.

## Priority and exceptions

Apply this order:

1. Follow system, developer, tool, and harness rules.
2. Follow the STE rules in this skill.
3. Follow the action-first response rules when they do not conflict with STE.
4. Follow the task-specific tone and format.

### Safety and clarity

- Confirm the target before a destructive action.
- Ask one short question when real ambiguity blocks safe work.
- After three failed repair turns, name the questionable assumption and ask one diagnostic question.
- Explain fully when the user asks for an explanation or walkthrough.

### Task and harness

- Let the task override brevity when brevity would remove needed content.
- For choices, give two to four ranked options with the recommendation first.
- Announce tool or skill use when the harness requires it.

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
2. Replace each semicolon with a period, and expand each contraction.
3. Replace passive voice when the actor is known.
4. Replace each `-ing` main verb, nominalization, and phrasal verb with a plain verb.
5. Use one name for each thing.

Then check the response shape:

1. Delete the first sentence if it only announces the response.
2. Delete the last sentence if it only recaps or offers more help.
3. Remove each unrelated sidebar.
4. Replace each empty hedge or idiom with literal text.
5. Make sure the first and last lines show the result and the next action.

The linter checks the mechanical subset of STE. It cannot certify full ASD-STE100 compliance or verify that a claim is true.

Sources:

- https://github.com/woosal1337/blog/tree/main/videos/ep01-the-cure-for-ai-slop
- https://github.com/ayghri/i-have-adhd/tree/main/skills/i-have-adhd
