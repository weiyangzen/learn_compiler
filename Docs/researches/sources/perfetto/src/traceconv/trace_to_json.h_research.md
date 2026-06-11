# Research: sources/perfetto/src/traceconv/trace_to_json.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_json.h`
- Purpose: declares JSON conversion with compression, truncation, and full-sort controls.
- Integration notes: depends on `Keep` from `trace_to_systrace.h`, reflecting that JSON export reuses systrace extraction logic.
