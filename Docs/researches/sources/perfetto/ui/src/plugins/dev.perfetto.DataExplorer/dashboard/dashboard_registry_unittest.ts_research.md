# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry_unittest.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry_unittest.ts`
- Purpose: unit coverage for `dashboard_registry` behaviors around exported-source storage, dashboard item validation, brush-filter parsing, chart/divider dependency rules, and grid placement/collision helpers.
- Important symbols: local factories `makeSource`, `makeChartItem`, `makeLabelItem`, `makeDividerItem`; constants under test include `DEFAULT_COL_SPAN`, `DEFAULT_ROW_SPAN`, `GRID_COLUMNS`; APIs under test include `dashboardRegistry`, `validateDashboardItems`, `parseBrushFilters`, `getDriversOf`, `getConsumersOf`, `isDriverChart`, `checkOverlap`, `findNonOverlappingPosition`.
- Dependencies: Jest-style `describe/test/expect`; `PerfettoSqlType` is only used to synthesize source-column metadata for registry tests.
- Integration role: documents the expected semantics of divider-based dashboard filter propagation. Tests define the contract that charts above a divider drive charts below it, and that exported sources are keyed and filtered by `graphId`.
- Risks/gaps: tests emphasize happy-path and rejection behavior, but do not show persistence-roundtrip coverage or ordering edge cases when multiple items share rows/cols. Divider logic is row-based only in tests; no assertions cover ambiguous same-row placements.
- Study notes: this file is the clearest spec for registry behavior without opening implementation. The comments around “stacked dividers” are especially useful because they explain intended brush-filter ownership.
