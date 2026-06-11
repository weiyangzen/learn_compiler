# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager_unittest.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager_unittest.ts`
- Purpose: regression and behavior tests for `HistoryManager`, covering node additions, connection edits, property mutations, deletion flows, redo semantics, size limits, and atomic undo-point expectations.
- Important symbols: repeated construction of `TableSourceNode`, `AggregationNode`, `FilterNode`; direct graph mutation with `addConnection`/`removeConnection`; explicit “Regression Tests for handleFilterAdd Bug”.
- Dependencies: concrete node classes, `registerCoreNodes()`, fake `Trace`/`SqlModules`, `PerfettoSqlType`, `ColumnInfo`, and `UIFilter`.
- Integration role: defines which graph mutations should be restorable through serialization/deserialization. It also documents that some values are normalized during deserialize, e.g. numeric strings becoming numbers.
- Risks/gaps: tests use direct node mutation before `pushState`, so they validate the snapshot engine more than the UI call sites. They do not cover label history, grouped nodes, dashboards, or multi-tab interactions.
- Study notes: the atomic-operation regression test is important context for `datagrid_node_creation.addFilter` and other mutators that try to combine multiple graph changes under one history entry.
