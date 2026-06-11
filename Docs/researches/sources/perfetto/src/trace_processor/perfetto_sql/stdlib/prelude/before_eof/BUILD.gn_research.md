# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/before_eof/BUILD.gn`
- Registers pre-EOF prelude sources: `functions.sql`, `metadata.sql`, `stats.sql`, `tables.sql`, `trace_bounds.sql`, `views.sql`. Integration: establishes built-ins that other modules assume exist early. Risk: ordering matters conceptually because later modules build on these wrappers/tables.
