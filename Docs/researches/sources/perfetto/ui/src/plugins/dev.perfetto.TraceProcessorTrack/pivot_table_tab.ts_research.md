# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/pivot_table_tab.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/pivot_table_tab.ts`
- Purpose: area-selection tab that opens a pivot-table view over selected slice tracks and can launch a backing SQL table tab for a row.
- Important symbols: `PivotTableTab`, `getOrCreateState`, filters on `ts + dur`, `ts`, and `track_id`; extra row button invoking `extensions.addLegacySqlTableTab`.
- Dependencies: `PivotTable`, `PivotTableState`, `SLICE_TABLE`, `resolveTableDefinition`, `SLICE_TRACK_KIND`, `areaSelectionsEqual`.
- Integration role: one of the area-selection tools registered by `TraceProcessorTrackPlugin`.
- Risks: `PivotTableState` is reused across selections with filters mutated in place; persistent user pivot configuration may outlive track context. If `trackIds` is empty, tab disappears rather than showing an explanatory empty state.
