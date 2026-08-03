# Technical Analysis: <Topic>

**Date:** <yyyy-mm-dd>
**Scope:** <what was analyzed — repo / module / flow>
**Author:** Claude (via /report-technical)

## 1. Summary

3-5 sentences: what was analyzed, the single most important finding, and
whether any action is required.

## 2. Scope & Method

What was in scope, what was explicitly out of scope, and how the
investigation was conducted (files read, flows traced, tools used).

## 3. Findings

Facts only — no recommendations here. Each finding grounded in a specific
file/function/flow reference.

### 3.1 <Finding area, e.g. "JWT verification flow">
- Finding, with file/function reference.
- Finding, with file/function reference.

### 3.2 <Finding area>
- ...

## 4. Diagrams

PlantUML diagrams for anything with real structure or flow worth
visualizing (architecture/component diagrams, sequence diagrams for
request/message/token flows, class or data-model diagrams). Each diagram is
valid, ready-to-render PlantUML syntax.

**To use in Confluence:** copy everything between (and including)
`@startuml` and `@enduml` into a Confluence PlantUML macro body — don't
include the surrounding markdown code fence, that's just for readability in
this file.

### 4.1 <Diagram title>
```plantuml
@startuml
' diagram content
@enduml
```

## 5. Risks

Concrete risks implied by the findings above (security, reliability,
maintainability, performance), each tied back to a finding in section 3.

## 6. Open Questions

Anything that could not be resolved from available code/docs — things that
need a human answer, not more code-reading.

## 7. Recommendations

Opinions and next steps, clearly separated from fact. Prioritized if there's
more than one.

## 8. Appendix

Supporting detail too granular for the main body (full trace, sample
payloads, config excerpts).