# Research: sources/perfetto/ui/src/core/selection_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/selection_manager.ts`
- Purpose: owns selection state, selection restoration, SQL-event resolution, details panel lifecycle, and selection-driven scrolling/tab/search side effects.
- Important symbols/config: `selectTrackEvent`, `selectArea`, `resolveSqlEvents`, `selectSqlEvent`, `selectSearchResult`, `scrollToSelection`, `getTimeSpanOfSelection`, `registerAreaSelectionTab`.
- Dependencies/integration: heavily tied to `Engine`, `TrackManagerImpl`, `NoteManagerImpl`, `ScrollHelper`, search result types, serialized state, modal UI, and dataset abstractions (`UnionDataset`).
- Risks/study notes: async selection-detail loads are serialized via `detailsPanelLimiter`; selection object is set only after details resolve for track events. SQL-event resolution groups tracks by dataset filter column, then unions datasets; this is powerful but complex and sensitive to dataset/filter correctness. Deserialization failures surface as a user modal instead of hard failure.
