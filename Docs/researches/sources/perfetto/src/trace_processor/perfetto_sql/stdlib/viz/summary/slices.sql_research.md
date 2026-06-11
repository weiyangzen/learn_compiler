# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/slices.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/slices.sql`
- Purpose: `_slice_track_summary` aggregates count/min/max duration/max depth per `track_id`. Integration: base summary reused by thread/process/track-event summaries. Risk: open-ended slices (`dur = -1`) are not excluded, so min/max semantics depend on source data.
