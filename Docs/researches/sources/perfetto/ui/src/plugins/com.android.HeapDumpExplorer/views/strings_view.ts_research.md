# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/strings_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/strings_view.ts`
Purpose: string-specific inventory view with summary stats and SQL-backed detailed listing/filtering. Important symbols: `buildQuery`, `makeUiSchema`, local summary `DataGrid`, nav filter `applyNavFilter`, background prefetch of `queries.getStringList` to compute totals/uniques. Dependencies: `SQL_PREAMBLE`, DataGrid SQL widgets, `queries.getStringList`, shared render helpers. Integration role: target of overview duplicate-string navigation and dedicated exploration surface for string memory. Risks/study notes: uses two data sources for the same domain: full in-memory rows for summary and SQLDataSource for grid; this doubles query cost but keeps grid export/filter behavior; unavailable HPROF string values lead to an explanatory empty state.
