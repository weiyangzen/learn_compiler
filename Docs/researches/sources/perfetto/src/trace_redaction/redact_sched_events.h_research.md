# Research: sources/perfetto/src/trace_redaction/redact_sched_events.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_sched_events.h`
- Purpose: declares schedule-event redaction plus the compact-sched `InternTable`.
- Important symbols: `InternTable::Push/Find/values`, `RedactSchedEvents::emplace_modifier`, and `emplace_waking_filter`.
- Dependencies: relies on `filtering.h`, `modify.h`, `trace_redaction_framework.h`, and pbzero sched/ftrace bundle types.
- Integration role: exposes only waking filter configuration; switch events are always rewritten, while waking events can be filtered away by not populating the parent payload.
- Study notes/risk: `InternTable` stores `std::string_view`s into its internal char array, so lifetime is tightly bound to the table object; no public setter exists for a distinct switch filter because switch redaction is modifier-only.
