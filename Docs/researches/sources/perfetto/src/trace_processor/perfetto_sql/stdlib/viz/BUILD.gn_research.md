# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/viz/BUILD.gn`
- Registers viz modules `flamegraph.sql`, `slices.sql`, `threads.sql`, `track_event_callstacks.sql` and depends on `summary`. Integration: UI/reporting-oriented SQL bundle. Risk: dependency on `summary` means build ordering matters.
