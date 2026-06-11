# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/history_manager.ts`
- Purpose: undo/redo manager for Data Explorer graph state using JSON snapshots.
- Important symbols: `MAX_HISTORY_SIZE = 10`; class `HistoryManager`; methods `pushState`, `undo`, `redo`, `canUndo`, `canRedo`, `clear`; internal comparison helper `serializeForComparison`.
- Dependencies: `serializeState`/`deserializeState`, plus `Trace` and `SqlModules` needed to rebuild live nodes from serialized snapshots.
- Integration role: instantiated per tab inside `DataExplorer.renderTabContent` and wrapped around tab state updates so meaningful graph changes become undo points.
- Risks: history entries store full serialized graphs, which can be expensive for large graphs. Equality suppression ignores `nodeLayouts` and `selectedNodes` only; label movement is still treated as meaningful history because labels remain serialized. `clear()` resets arrays/index but leaves `lastSerializedState` intact, so the next `pushState` after clear may still compare against stale content.
- Study notes: undo/redo is intentionally graph-structure focused, not canvas-navigation focused. The implementation depends on callers grouping related mutations into a single state update.
