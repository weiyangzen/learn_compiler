# Research: sources/perfetto/src/trace_processor/plugins/create_view_function/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_view_function/BUILD.gn`
Builds the `create_view_function` plugin when SQLite support is enabled. Dependencies point to SQL parsing, connection execution, and plugin registration, but not table-generation helpers, consistent with simple SQL text rewriting.
