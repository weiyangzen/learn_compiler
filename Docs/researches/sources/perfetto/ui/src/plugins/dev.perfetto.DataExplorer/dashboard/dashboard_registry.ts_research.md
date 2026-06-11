# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/dashboard/dashboard_registry.ts`
- Purpose: shared data model and helper utilities for dashboard sources, items, layout, driver/consumer relationships, serialization, and exported-source registry.
- Important symbols: `DashboardDataSource`, `DashboardChart`, `DashboardLabel`, `DashboardDivider`, `DashboardItem`, brush-filter type, layout constants (`GRID_COLUMNS`, spans, `GRID_MARGIN`), global singleton `dashboardRegistry`, and helpers like `getDriversOf`, `getConsumersOf`, `isDriverChart`, `getLinkedSourceNodeIds`, `checkOverlap`, `findNonOverlappingPosition`, `validateDashboardItems`, `parseBrushFilters`.
- Dependencies/integration: pure model/helper layer used by dashboard UI and source-publishing nodes; `ChartConfig` comes from query-builder visualization nodes.
- Behavior: divider items have `DIVIDER_ROW_SPAN = 0` and partition the dashboard into “driver” and “consumer” chart segments; overlap detection intentionally enforces a one-cell gap by using strict `<` comparisons against expanded bounds.
- Risks: the exported-source pool is a global singleton, so lifecycle cleanup must be done carefully elsewhere; cross-source linking is based only on identical column names; validation functions are shallow and mostly structural.
- Study notes: this file is the best place to understand dashboard persistence and the semantic meaning of divider placement.
