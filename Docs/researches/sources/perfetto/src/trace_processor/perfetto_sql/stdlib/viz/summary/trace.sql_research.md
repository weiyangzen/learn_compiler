# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/trace.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/summary/trace.sql`
- Purpose: tiny helper `_is_linux_machine(machine_id)` based on `metadata(system_name='Linux')`. Integration: lets viz code gate Linux-only interpretations such as kernel-thread detection. Risk: metadata-driven OS detection is only as reliable as import metadata.
