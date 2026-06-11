# Research: sources/perfetto/src/trace_processor/plugins/core_functions/BUILD.gn

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/core_functions/BUILD.gn`
Build target for core SQL functions/window functions; sources are only headers plus `plugin.cc`. Dependencies show it is a light sqlite/plugin extension layer with no storage dependency. Study note: window function implementation is header-only in this subset.
