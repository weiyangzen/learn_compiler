# Research: sources/perfetto/ui/src/components/widgets/datagrid/datagrid_toolbar.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/datagrid_toolbar.ts`
Purpose: Toolbar and chip primitives for the datagrid header area, including filter chips and drill-down breadcrumbs. Important symbols: `GridFilterBar`, `GridFilterChip`, `DataGridToolbar`, `DrillDownField`; toolbar suppresses rendering entirely when both sides and chips are empty. Dependencies/integration: uses shared `Box`, `Button`, `Chip`, `Stack`, `StackAuto`, and is driven by `datagrid.ts`. Risks/study notes: drill-down display is presentational only; “Back to pivot” is shown only when both drill-down fields and callback are provided.
