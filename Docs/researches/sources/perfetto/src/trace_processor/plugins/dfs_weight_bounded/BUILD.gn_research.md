# Research: sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/BUILD.gn

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/dfs_weight_bounded/BUILD.gn`
Generates tables and builds `dfs_weight_bounded`; it also depends on `metrics_impl_zero` and `protozero`, signaling protobuf-encoded repeated-field inputs rather than plain SQL scalars. The plugin is always compiled under SQLite TP support.
