# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/recent_graphs.ts`
- Purpose: localStorage-backed persistence and sidebar UI for recent Data Explorer graphs, with a hidden “working slot” at index `0`.
- Important symbols:
  `RECENT_GRAPH_ENTRY_SCHEMA`, `RecentGraphsStorage`, singleton `recentGraphsStorage`, `RecentGraphCard`, `RecentGraphsSection`.
- Dependencies: Mithril, `zod` for storage validation, `serializeState`, `getAllNodes`, card/button widgets, semantic icons.
- Integration role: persists current graph state across sessions, manages transition from current work to historical entries, and renders load/star/rename/remove affordances.
- Risks:
  storage policy is index-sensitive: removing or editing index `0` can affect the hidden working slot if callers misuse indices.
  `generateName()` uses locale formatting and minute precision only; multiple finalizations within a minute may collide visually.
  Direct singleton state means tests and multiple consumers share mutable process-global storage.
  `saveCurrentState` ignores empty graphs, so clearing to empty does not overwrite a previously persisted graph.
- Study notes: starred graphs are exempt from `maxItems` trimming; UI intentionally skips index `0` and sorts starred before unstarred without reordering underlying storage.
