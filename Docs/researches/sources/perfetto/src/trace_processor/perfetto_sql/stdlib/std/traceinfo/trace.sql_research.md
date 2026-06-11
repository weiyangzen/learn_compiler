# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/trace.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/traceinfo/trace.sql`
- Purpose: build `_metadata_by_trace`, a pivoted trace summary. Dependencies: raw `metadata`, `extract_metadata_for_trace`, `extract_metadata_for_machine`; it also aggregates distinct machine names per trace. Integration: reusable trace inventory table for multi-trace sessions. Risk: only metadata-backed traces appear; machine labeling falls back to `'Machine ' || machine_id`.
