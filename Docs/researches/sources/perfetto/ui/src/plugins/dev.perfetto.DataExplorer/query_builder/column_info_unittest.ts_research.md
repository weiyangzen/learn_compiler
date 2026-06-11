# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info_unittest.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/column_info_unittest.ts`
- Purpose: unit tests for `column_info` normalization helpers.
- Important symbols/configuration: explicit `PerfettoSqlType` fixtures and checks against `PerfettoSqlTypes`.
- Locked behaviors: unchecked-by-default construction, alias-to-name promotion in `newColumnInfo`, optional checked override, alias clearing, and type preservation including timestamp types.
- Risks: assertions mix structural equality and reference identity expectations (`result.type === intType`), so implementation refactors that clone types may fail tests.
- Study notes: comments make the intended semantics explicit: child nodes should see aliased names as the new canonical names.
