# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/pbtxt_import_unittest.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/pbtxt_import_unittest.ts`
- Purpose: exhaustive Vitest coverage for pbtxt import/conversion helpers, especially `detectAndWrapPbtxt`, `decomposeStructuredQuery`, `templateSpecToMetricsState`, `metricSpecToMetricsState`, and `buildNodesFromTemplateSpec`.
- Important symbols/configuration: uses generated `protos`, `NodeType`, `deserializeState`, `registerCoreNodes`, mocked `SqlModules`, mocked `Trace`, and `PerfettoSqlType` fixtures to validate both raw graph construction and hydrated-node validation.
- Dependencies/integration: exercises import code against Data Explorer graph concepts (`Table`, `Filter`, `Aggregation`, `Join`, `Metrics`, etc.), JSON serialization/deserialization, and node registry registration.
- Locked behaviors: source selection fallbacks (`table` vs `sql`), chaining order (`filter -> group_by -> sort -> limit`), filter-group lowering, shared-query resolution via `innerQueryId`, metrics/template field mapping, ignored proto fields, and layout assignment only for source/root nodes.
- Risks: this suite is large and behaviorally dense; small importer changes can break many expectations. Some assertions encode implementation details like skipped redundant `select_columns`, root-node composition, or defaulting unknown filter ops to `=`.
- Study notes: the end-to-end tests are the best specification of the importer contract, especially around join fixups, checked columns, protobuf empty-string alias handling, and the distinction between dockable nodes and positioned nodes.
