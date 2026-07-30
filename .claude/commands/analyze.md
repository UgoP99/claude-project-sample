Investigate the following in ANALYSIS mode, following the "Analysis workflow"
section of CLAUDE.md. Do not modify any code in this command.

Scope / question: $ARGUMENTS

Steps:
1. Confirm scope: what is being analyzed, for whom, and what decision this
   should support. If genuinely unclear, ask one clarifying question first.
2. Investigate: read the relevant code, configs, and docs. Trace actual
   behavior — don't infer from naming alone. Note file paths as you go so
   findings can be grounded later.
3. Produce a raw findings list (facts only, no recommendations yet), each
   findng tied to a specific file/function/flow.
4. Identify open questions or unknowns you could not resolve from the
   available code/docs — list them explicitly rather than guessing.
5. Stop here and confirm with the user which report template to generate
   (`/report-technical` or `/report-business`) unless they already specified
   one.
