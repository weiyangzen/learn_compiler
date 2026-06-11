# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/render_thread.sql

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/render_thread.sql`
Purpose: records `RenderThread` UTIDs by process. Key symbol: `_render_thread_per_process`. Integration role: a small lookup table for modules needing to associate app processes with their render thread. Risks/study: exact match on thread name `RenderThread` means renamed/vendor variants are ignored.
