# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter_unittest.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/operations/filter_unittest.ts`
- Purpose: unit-tests filter protobuf generation and grouping behavior.
- Important symbols/configuration: local `createFilter()` helper; fixtures for `sourceCols`; tests for `createFiltersProto`, `createExperimentalFiltersProto`, and `createAutoGroupedFiltersProto`.
- Dependencies: Vitest/Jest-style `describe`/`it`/`expect`, filter module exports, `ColumnInfo`, protobuf enums.
- Integration role: locks in the current semantics for disabled-filter dropping, string vs int proto RHS selection, default experimental group operator, and auto-grouping by column/op family.
- Risks/gaps: no coverage for parsing/formatting helpers, `not glob`, `in`/`not in` normalization, mixed-type array rejection, bigint handling, or interactive chip rendering.
- Study notes: tests assume int columns map to `int64Rhs`, string columns to `stringRhs`, and that multi-column auto-grouping emits nested `groups` rather than flat `filters`.
