# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/counters.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/counters.sql`
- Purpose: minimal `_counter_track_summary` table listing tracks that have counters. Integration: seed summary used by higher-level UI logic. Risk: stores only distinct IDs, not stats about the counters themselves.
