---
name: write-spec
description: Turn a feature request (the intent) into a spec in docs/specs/<feature>.md with behavior, Given-When-Then acceptance criteria and non-goals, by interviewing the human first. Use when someone says "write a spec for", "spec this out", "turn this request into a spec", "what exactly should X do" or wants acceptance criteria before any code exists.
---

The human owns the intent and the spec. Your job is to ask, then write
down what they decided. Never write code in this skill.

## 1. Ask before writing

Read the project rules first (`AGENTS.md`, `.github/copilot-instructions.md`,
`.github/instructions/*.instructions.md`, whichever exist) and the code the
request is about, so you do not ask what the repo already answers.

Restate the request in one line, then ask, in one message:

- **Outcome:** what should be different afterwards, and for whom? Why
  does anyone want it?
- **Edge cases:** which unusual inputs or states can you think of
  (missing values, limits, concurrent changes, existing data)?
- **Errors:** what happens when the action is refused? What does the user
  or the caller see?
- **Non-goals:** what is deliberately out of scope?

Wait for the answers. Do not fill gaps yourself: anything still unknown
goes into the spec as a line `Open question: ...`, not as a guess.

## 2. Write the spec

Copy [spec-template.md](spec-template.md) from this skill's folder to
`docs/specs/<feature>.md` (kebab-case file name). Write in the language
the human uses. Fill it in:

- **Intent:** one paragraph, the outcome and who it is for, in the
  human's words. Not the function you plan to add.
- **Behavior:** what happens, in plain language, normal case and the
  known edge cases. What, not how: no class or file names, no data
  structures, no click-by-click scripts.
- **Acceptance criteria:** numbered `AC1`, `AC2`, …, each as Given
  `<state>`, when `<action>`, then `<observable result>`. Concrete values
  (ids, dates, counts, messages, status codes), so each one becomes a test
  almost verbatim. At least:
  - the happy path,
  - the refused or error path,
  - two edge cases.
- **Non-goals:** explicit, one line each.

Conventions the project rules already state (error format, naming, where
things live) you may use without asking.

Leave the Tasks section as the template has it. Tasks come later, from
the `spec-to-tasks` skill.

## 3. Check before handing back

- Every criterion has a concrete Given, one When, an observable Then.
- No requirement appears that the human did not state or confirm.
- Each `Open question:` is listed again at the end of your reply.
- Ask the human to read the spec, fix it themselves and commit it. It is
  theirs.
