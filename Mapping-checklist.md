# Mapping checklist

Use this when drawing a new map in the repo format.

## Before you draw

- [x] Scope agreed: start event, end event, what is out
- [x] 2 people who do the work identified
- [x] 1 person who receives the output identified
- [x] Volumes requested: cases per day, peak day
- [x] 5 real recent cases collected to walk through

## As-is

- [x] Mapped from real cases, not from the procedure document
- [x] Every rework loop drawn with its rate
- [x] Each step has owner, system, touch time, wait time
- [x] Control labelled Full, Partial or None on every step
- [x] Each pain point has a number or is marked as an opinion
- [x] Email, spreadsheets and paper listed as systems
- [x] Validated with the people who do the work

## To-be

- [x] Every change traces to an as-is pain point
- [x] Human decision points drawn
- [x] Failure path drawn: what happens when the new system is down or unsure
- [x] Each change has a type, an effort size and an owner
- [x] Steps outside the team's control have an Agree action, not a build action

## Measures

- [x] Before value from a named source, or marked to be baselined
- [x] Target agreed with the business owner
- [x] Source of the measure exists today or is in scope to build

## Mermaid tips

| Need | Syntax |
|---|---|
| Swimlane | subgraph Name ... end |
| Decision | A{Question?} |
| Start or end | A([Label]) |
| Labelled arrow | A -- Yes --> B |
| Information flow | A -.-> B |
| Left to right | flowchart LR |
| Top to bottom | flowchart TD |

Keep labels under 8 words. Put detail in the step table, not in the box.

## Before you commit

The Docs check workflow will fail the push if a table has a blank cell, a code fence is unbalanced or a relative link is broken. Fill every cell. Use n/a where a value does not apply.

Back to [[Home]]
