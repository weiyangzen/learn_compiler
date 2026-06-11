# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/BUILD.gn`
- Defines umbrella source set `prelude` with no direct sources and deps on `after_eof` and `before_eof`. Its role is load-order/configuration glue; risk is conceptual, not runtime: consumers must understand that useful content lives in dependency source sets.
