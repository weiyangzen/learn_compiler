# Research: sources/perfetto/src/trace_processor/plugins/layout_functions/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/layout_functions/BUILD.gn`
Build file for layout-related window functions. Links SQLite, basic types, base/plugin infrastructure, Perfetto SQL engine, and SQLite utilities. Integration role: bundles window-function-based layout packing into plugin registration. Study note: no storage dependency because the function is stateful over window rows only.
