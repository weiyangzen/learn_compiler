# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.ts`
- Purpose: reusable query-results renderer supporting error state, `DataGrid` success state, export/debug-track actions, multi-statement warning, and clickable `id` columns.
- Important symbols/config: `ID_TABLE_OPTIONS`, `ResultsData` union, `selectedIdTable`, `renderIdCell()`, `resolveIdTable()/detectAutoTable()/isSliceish()`.
- Dependencies/integration: uses `DataGrid`, `AddDebugTrackMenu`, schema registry types, `Trace`, `Anchor`, `PopupMenu`, `Popup`.
- Risks/study notes: auto ID linking only recognizes a slice-like shape (`id/ts/dur/track_id`); `bigint` IDs are narrowed with `Number()`, which can lose precision for large values; disabled-tags bug is visible in Chrome page, not here.
