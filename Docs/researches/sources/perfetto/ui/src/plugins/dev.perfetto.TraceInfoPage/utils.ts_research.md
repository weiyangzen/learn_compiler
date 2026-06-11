# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/utils.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceInfoPage/utils.ts`
- Purpose: shared trace-info helpers for tab-key validation, trace indexing, stat loading, category grouping, and reusable category-grid rendering.
- Important symbols: `ALL_TAB_KEYS`, `TabKey`, `isValidTabKey`, `statsSpec`, `getTraceInfos`, `loadStatsWithFilter`, `groupByCategory`, `renderErrorCategoryCard`, `renderCategorySection`.
- Dependencies: `Engine`, Mithril, grid/card/tooltip/icon widgets.
- Integration role: central utility layer used by most trace-info tabs to avoid duplicating stats/category logic.
- Risks: `whereClause` is interpolated directly into SQL; safe in current internal uses, but the helper is not hardened for arbitrary caller input.
