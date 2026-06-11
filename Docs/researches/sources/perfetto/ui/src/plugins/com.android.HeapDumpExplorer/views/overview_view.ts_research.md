# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/overview_view.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/views/overview_view.ts`
Purpose: default HDE landing page summarizing dump/process info, retained bytes by heap, and duplicate bitmap/string/array groups with navigation links. Important symbols: static schemas `HEAP_SCHEMA` and `INFO_SCHEMA`, per-duplicate schema builders, `renderDuplicateSection`, `showDefaultChangedHint` callout and dismiss/back handlers. Dependencies: `DataGrid`, `Callout`, `Button`, formatting helpers, `OverviewData`, navigation. Integration role: first-stop summary and hub into more detailed tabs, especially via duplicate-group actions. Risks/study notes: duplicate sections only render when query layer produced data; strings/bitmaps empty states are conditional on `hasFieldValues`, reflecting format capability rather than absence alone.
