# Research: sources/perfetto/ui/src/plugins/org.chromium.V8/v8_runtime_call_stats_tab.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.V8/v8_runtime_call_stats_tab.ts`
- Purpose: tab implementation that derives, filters, visualizes, and exports V8 runtime call stats from trace `args` attached to slices.
- Important symbols/config: `V8_RCS_SQL_SCHEMA`, `GROUP_COLORS`, `selectedGroups`, `loadData`, `updateSqlView`, `RcsJsonExporter`; the grid defaults to a pivot grouped by `v8_rcs_group` with duration/count aggregates.
- Dependencies: Mithril, `DataGrid`, `SQLDataSource`, trace `selection`, `track_kinds`, `PopupMultiSelect`, `DownloadToFileButton`, and substantial trace-processor SQL including `CREATE OR REPLACE PERFETTO VIEW v8_rcs_view`.
- Integration role: selection-sensitive analytics tab; it reacts to area/track/slice selection, creates a trace-processor view, then feeds that view into a generic SQL-backed grid.
- Risks: SQL is built via string interpolation for ids/timestamps/group names; inputs appear internal but the pattern is still brittle. Percent calculations divide by global sums and may need scrutiny for zero-total cases. Selection race handling relies on `previousSelection === selection` identity checks after async work.
