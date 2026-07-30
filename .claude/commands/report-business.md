Turn the current findings (from `/analyze`, or from this session's investigation)
into a business-facing analysis report.

Topic: $ARGUMENTS

Delegate to the `business-analyst` subagent (see .claude/agents/business-analyst.md).

Use the structure in `analysis/templates/business-analysis-template.md` exactly.
Write for a non-technical stakeholder: lead with impact and risk in plain
language, push implementation detail into an appendix or leave it out.
Every claim about cost, risk, or timeline must be traceable back to a
technical finding — no invented numbers.

Write the completed report to:
`analysis/outputs/<yyyy-mm-dd>-<short-topic-slug>-business.md`

After writing the file, print a 3-5 sentence executive summary in the chat —
do not paste the whole report inline.
