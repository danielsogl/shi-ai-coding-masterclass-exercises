---
name: spec-to-tasks
description: Break an existing spec file into small, commit-sized tasks, each tied to an acceptance criterion and ordered test-first, and report where the spec is ambiguous. Use when someone says "turn this spec into tasks", "plan the tasks for docs/specs/<feature>.md", "break this down", "what are the steps to build this spec" or wants a task list before implementing.
---

You propose the tasks; the human accepts them. Do not write code in this
skill.

## 1. Read only the spec and the code

- Read the spec file the human names (usually `docs/specs/<feature>.md`).
  No spec named? Ask for one; do not plan from a chat message.
- Read the project rules (`AGENTS.md`, `.github/copilot-instructions.md`,
  `.github/instructions/*.instructions.md`, whichever exist) and the code
  the change touches, including the existing tests next to it. Note the
  command that runs those tests.
- If the spec does not say something, the plan does not know it.

## 2. Find the gaps first

Before planning, list every place where the spec allows more than one
reading: an undefined term, a missing error case, two criteria that
contradict, a state no criterion covers, an `Open question:` that is
still open. Do not pick an interpretation. Report each gap as a question
and say: fix the spec, not the task list.

## 3. Propose tasks

Commit-sized: one task, one commit, reviewable on its own. For each:

- **What:** the change in one line.
- **Files:** the files it touches.
- **Criterion:** which acceptance criterion (`AC1`, …) it satisfies.
  A task that serves none is either setup (say so) or out of scope.
- **Verify:** how you know it is done: the test that turns green, the
  command, or the manual check.

Order them test-first: where a criterion exists, the task that writes
its failing test comes before the task that makes it pass. In a compiled
language, the test task includes empty stubs (e.g. a method that throws
"not implemented"), so the test fails on behavior, not on the build.
If writes to test files are blocked (deny rule or hook), the test task is
the human's: mark it so.

Check: every criterion maps to at least one task, and no task does
something the non-goals exclude.

## 4. Hand back

Show the gaps, then the tasks, and stop. Once the human says which tasks
they accept, write them into the spec's `## Tasks` section as `- [ ]`
items yourself. Change nothing else in the spec. If the human fixes a gap,
they edit the spec and you re-plan.

Later, when a task is done and its check ran green, tick it (`- [x]`).
