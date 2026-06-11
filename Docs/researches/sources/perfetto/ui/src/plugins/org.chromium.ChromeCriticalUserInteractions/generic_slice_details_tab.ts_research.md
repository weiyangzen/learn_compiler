# Research: sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/generic_slice_details_tab.ts

Source group: `group-007604-81daa6927348`
Grouped report: `Docs/researches/groups/group-007604-81daa6927348_research.md`

## `sources/perfetto/ui/src/plugins/org.chromium.ChromeCriticalUserInteractions/generic_slice_details_tab.ts`
- Purpose: generic details panel that fetches one row from an arbitrary SQL table and renders its columns as a tree.
- Important symbols: `ColumnConfig`, `Columns`, `GenericSliceDetailsTab`, `load()`, `render()`, optional `columns` mapping for display-name overrides.
- Dependencies/integration: uses `Trace.engine.query`, `sqlValueToReadableString`, `DetailsShell`, `GridLayout`, `Tree`, `SqlRef`.
- Risks/study notes: SQL is assembled via string interpolation of `sqlTableName` and `id`; safe only if those values are internal/trusted. It renders all returned fields verbatim when no column config is provided, so schema drift directly changes UI.
