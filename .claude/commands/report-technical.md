Turn the current findings (from `/analyze`, or from this session's investigation)
into a technical analysis report.

Topic: $ARGUMENTS

Delegate to the `technical-analyst` subagent (see .claude/agents/technical-analyst.md).

Use the structure in `analysis/templates/technical-analysis-template.md` exactly —
do not invent a different structure. Ground every claim in a specific file,
function, flow, or log/trace. Separate "Findings" (facts) from
"Recommendations" (opinions/next steps) clearly. Include PlantUML diagrams
(section 4) for structural or sequential findings — architecture, flows,
data models — each a complete, valid, ready-to-paste-into-Confluence
`@startuml`/`@enduml` block.

Write the completed report to:
`analysis/outputs/<yyyy-mm-dd>-<short-topic-slug>-technical.md`

After writing the file, print a 3-5 sentence summary of the key findings in
the chat — do not paste the whole report inline.