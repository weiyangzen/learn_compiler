# Research: sources/perfetto/src/traceconv/trace_to_systrace.h

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_systrace.h`
- Purpose: declares systrace conversion and the reusable `ExtractSystrace` helper; defines truncation policy enum `Keep`.
- Study notes: this header is the small abstraction boundary between full CLI modes and the lower-level TP-to-text formatting helpers.
