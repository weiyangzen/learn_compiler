# Research: sources/perfetto/ui/src/components/widgets/charts/treemap_loader.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/treemap_loader.ts`
Purpose: SQL-backed loader for flat or 2-level treemap data with aggregation, per-group limits, and label/group filters. Important symbols: `SQLTreemapLoaderOpts`, `TreemapLoaderConfig`, `SQLTreemapLoader.buildQueryConfig`, `parseGrouped`, `parseFlat`; grouped mode aliases `_group/_label/_value` and rolls group totals up in TS after query execution. Dependencies/integration: extends `SQLChartLoader`, uses `ChartSource`, `inFilter`, `ChartAggregation`, and feeds `treemap.ts`. Risks/study notes: hierarchy depth is capped at one optional group plus leaves; ordering is descending by measure but intra-group/flat stability depends on shared query builder; null group/label names are replaced with display placeholders.
