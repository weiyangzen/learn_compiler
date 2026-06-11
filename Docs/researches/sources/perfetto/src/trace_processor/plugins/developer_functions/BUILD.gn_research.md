# Research: sources/perfetto/src/trace_processor/plugins/developer_functions/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/developer_functions/BUILD.gn`
Generates developer-only tables and builds the `developer_functions` plugin. Dependencies are lighter than most SQL plugins because this feature is a static table decoder over existing dataframe/query-plan structures, gated later by config.
