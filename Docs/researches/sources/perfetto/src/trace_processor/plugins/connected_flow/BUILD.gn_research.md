# Research: sources/perfetto/src/trace_processor/plugins/connected_flow/BUILD.gn

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/connected_flow/BUILD.gn`
Builds generated table code, the connected-flow plugin, and unit tests, with explicit deps on `ancestor` and `descendant`. This shows connected-flow is a higher-level traversal plugin composed from lower-level relative-traversal helpers plus flow tables. Study note: table generation is part of the plugin’s returned-schema contract.
