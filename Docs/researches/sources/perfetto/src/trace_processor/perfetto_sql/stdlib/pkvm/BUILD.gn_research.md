# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pkvm/BUILD.gn`
- Declares `perfetto_sql_source_set("pkvm")` with only `hypervisor.sql`. Integration is purely build-time exposure through `perfetto_sql.gni`; main risk is source-list drift if new pKVM SQL files appear but are not added here.
