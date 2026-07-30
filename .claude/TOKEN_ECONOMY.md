# Token Economy Rules

Read once at the start of a session if the task looks large (many files,
long investigation, big report). These rules govern how Claude should work
in this project to minimize token consumption without losing quality.

## 1. Read narrow, not wide

- Never read a whole directory to find one thing. Use `Grep`/`Glob` to
  locate the relevant file(s) first, then `Read` only those.
- Never re-read a file already read earlier in the same session unless it
  changed. Trust what's already in context.
- For large files, read with `offset`/`limit` around the relevant section
  instead of the whole file, when the target location is already known
  (e.g. from a grep match).
- Prefer `grep -n` style targeted search output over dumping full file
  contents to locate a symbol, string, or pattern.

## 2. Write narrow, not wide

- Use targeted edits (`Edit`/diff-style changes) instead of rewriting whole
  files, unless the file is new or the whole file is genuinely changing.
- Don't restate unchanged code back to the user — show only the diff or the
  new/changed lines, plus enough surrounding context to locate them.
- Don't paste full file contents into chat after writing them; confirm the
  path and a one-line summary of what changed instead.

## 3. Keep persistent context small

- `CLAUDE.md` is loaded on every session — keep it short. Workflow detail
  that only applies to one command belongs in that command file (loaded
  only when the command runs), not in `CLAUDE.md`.
- Don't add narrative/explanation to `CLAUDE.md` — rules and facts only.
- Periodically prune `CLAUDE.md` and `docs/architecture.md`: delete
  anything no longer true or no longer decision-relevant instead of letting
  it accumulate.

## 4. Manage the conversation window actively

- On a long session that has moved to a new subtask unrelated to earlier
  work, tell the user you'd recommend running `/compact` or starting a new
  session — don't silently carry a large, increasingly irrelevant history
  forward.
- When a plan is approved and execution begins, don't re-summarize the
  whole plan again in the next reply — reference it ("proceeding with step
  2 as outlined").

## 5. Subagents: use only when they save tokens overall

- A subagent call has fixed overhead. Use one when the sub-task is genuinely
  separable and would otherwise pollute the main context with a lot of
  exploration (e.g. a full codebase review). Don't delegate a two-file read
  to a subagent.
- Don't chain subagents unnecessarily — one focused delegation, not a
  pipeline, unless the task truly has independent stages.

## 6. Output discipline

- Match response length to the question. A yes/no or single-fact question
  gets a short answer, not a report.
- No filler acknowledgments ("Great question!", restating the request back
  in full before answering).
- In ANALYSIS mode, write the full report to a file — don't also paste the
  entire report into the chat response (a short summary in chat is enough;
  see the report-* commands).
- Don't generate example/sample data, boilerplate comments, or explanatory
  prose the user didn't ask for "for completeness."

## 7. Tool-call discipline

- Batch independent read-only lookups in parallel rather than issuing them
  one at a time across multiple turns, when the tool interface allows it.
- Before running a broad search (e.g. searching the whole repo for a common
  term), narrow by directory or file type first if the target area is
  already known from context.

## What this does NOT mean

Token economy never justifies: skipping verification, silently reducing
scope, guessing instead of reading the actual file, or producing incomplete/
placeholder code to save output tokens. Correctness and completeness of the
actual deliverable come first — these rules cut waste, not substance.
