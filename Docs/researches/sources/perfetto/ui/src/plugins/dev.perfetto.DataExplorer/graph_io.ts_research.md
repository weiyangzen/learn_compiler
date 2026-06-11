# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/graph_io.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/graph_io.ts`
- Purpose: graph/tab import-export and template-loading layer, including file handling, fetch-based example loading, generated starter graphs, and whole-tab serialization with dashboards.
- Important symbols: `GraphIODeps`; loaders `confirmAndFinalizeCurrentGraph`, `loadGraphFromJson`, `loadGraphFromPath`, `createDataExplorerGraph`; import/export APIs `exportGraph`, `importGraph`, `exportTab`, `importTab`; tab-export types `SerializedTabExport`, `deserializeDashboardsFromExport`, `isSerializedTabExport`.
- Dependencies: Mithril for modal content, `assetSrc`, modal helpers, `serializeState`/`deserializeState`, `downloadJsonFile`, `nodeRegistry`, `SlicesSourceNode`, recent-graph storage, pbtxt import, dashboard serialization/parsing helpers, and `SqlModules` table availability checks.
- Integration role: this is the boundary between in-memory graph state and external representations. `DataExplorer` uses it for shortcuts and buttons; the plugin uses compatible dashboard serialization helpers for persistent storage.
- Risks: `loadGraphFromJson` always cleans existing nodes before deserializing, so deserialize failures after cleanup could leave the current tab emptied unless caller protection exists elsewhere. `createDataExplorerGraph` performs layout heuristics inline with several magic numbers and no stable ordering guarantee beyond `sqlModules.listTables()`. `importTab` accepts plain graph JSON for backward compatibility, so malformed “tab exports” may quietly fall back to graph import.
- Study notes: `createDataExplorerGraph` is effectively a generated starter workspace: core tables on the left, slice/high-importance sources on the right, plus labels. The dashboard export format is versioned independently (`version: 1`) from permalink storage.
