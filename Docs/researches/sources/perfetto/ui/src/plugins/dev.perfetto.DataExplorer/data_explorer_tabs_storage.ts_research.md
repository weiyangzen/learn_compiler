# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer_tabs_storage.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/data_explorer_tabs_storage.ts`
- Purpose: localStorage persistence layer for multi-tab Data Explorer state plus helpers for naming tabs, creating empty state, and serializing/deserializing per-tab dashboards.
- Important symbols: storage key `perfettoDataExplorerTabs`; Zod schemas `PERSISTED_DATA_EXPLORER_TAB_SCHEMA`, `PERSISTED_DASHBOARD_SCHEMA`, `PERSISTED_DATA_EXPLORER_TABS_STATE_SCHEMA`; singleton `dataExplorerTabsStorage`; helpers `createNewTabName`, `createEmptyState`, `serializeDashboardsForTab`, `deserializeDashboardsForTab`, `serializeAllDashboards`.
- Dependencies: `zod` for schema validation, `shortUuid` for fallback dashboard creation, `serializeState` for graph JSON, and dashboard-registry helpers `serializeDashboardItems`, `validateDashboardItems`, `parseBrushFilters`.
- Integration role: bridges live `DataExplorerTab` objects to a flat persisted model where graphs and dashboards are stored separately and dashboards point back to `graphTabId`. This format is reused by the main plugin when rehydrating tabs.
- Risks: `brushFilters` serialization converts `bigint` to `Number`, which can silently lose precision. Empty dashboards are still serialized as entries with empty arrays/maps, so storage size may grow with many tabs. Validation is forgiving: invalid dashboard items/filters degrade to empty arrays/maps rather than surfacing corruption.
- Study notes: schema comments show backward-compat intent. The flat `dashboards` array is the key structural change versus older per-tab-only persistence.
