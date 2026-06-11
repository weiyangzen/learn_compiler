# Research: sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/components.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.HeapDumpExplorer/components.ts`
- Purpose: shared UI/helpers for Heap Dump Explorer views: object links, collapsible sections, size/count renderers, path rendering, bitmap preview, and SQL-backed row counting.
- Key symbols: `InstanceLink`, `Section`, `sizeRenderer`, `countRenderer`, `shortClassName`, `COL_INFO`, `colHeader`, `SQL_PREAMBLE`, `RowCounter`, `PrimOrRefCell`, `BitmapImage`, `renderPath`.
- Dependencies: Mithril, DataGrid filter SQL helpers, heap-explorer local types (`InstanceRow`, `PathEntry`, `PrimOrRef`, `NavState`), tooltip/icon widgets.
- Integration role: foundational UI toolkit for heap explorer screens, especially navigable object references and explanatory column metadata.
- Risks/study notes: `Section()` stores open state in a closure-local variable, so component identity matters; `RowCounter` issues count queries on every filter change; `BitmapImage` creates/revokes blob URLs manually and uses canvas for RGBA raw buffers.
