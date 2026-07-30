Perform a code review of the following (a diff, file, or set of files):

$ARGUMENTS

Delegate to the `code-reviewer` subagent (see .claude/agents/code-reviewer.md).

Cover, in this order:
1. Correctness — does it do what it claims to do; edge cases; error handling.
2. Consistency — does it follow existing project conventions (see CLAUDE.md
   "Conventions" section and surrounding code)?
3. Risk — anything that could silently fail in production, any breaking change
   to a shared/foundational component, any security concern (secrets, input
   validation, auth/JWT handling, injection).
4. Maintainability — naming, duplication, complexity.

Output format:
- A short verdict line (Approve / Approve with comments / Needs changes).
- A numbered list of findings, each tagged [blocking] or [suggestion], each
  pointing at a specific file/line.
- Do not rewrite the code yourself unless explicitly asked to.
