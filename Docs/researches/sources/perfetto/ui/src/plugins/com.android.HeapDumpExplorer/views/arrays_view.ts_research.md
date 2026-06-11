# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/arrays_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/arrays_view.ts`
Purpose: reachable primitive-array listing keyed by precomputed `array_data_hash`, with optional deep-link filtering. Important symbols: `buildQuery`, `makeUiSchema`, `applyNavFilter`, `hasFieldValues` gate returning `EmptyState`. Dependencies: engine/DataGrid/SQLDataSource, `dumpFilterSql`, shared render helpers. Integration role: overview duplicate-array cards navigate here using `arrayHash`, and object-detail view can further inspect specific arrays. Risks/study notes: view only shows rows with `od.array_data_hash IS NOT NULL`, so object arrays or dumps without field data are excluded by design; initial hash filter is cleared from nav state after use.
