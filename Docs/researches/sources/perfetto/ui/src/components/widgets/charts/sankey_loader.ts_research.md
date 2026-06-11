# Research: sources/perfetto/ui/src/components/widgets/charts/sankey_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/sankey_loader.ts`
- Purpose: SQL-backed loader that aggregates source-target-value triplets into Sankey nodes and links.
- Important symbols/config: `SQLSankeyLoader.buildQueryConfig()` uses two dimensions aliased as `_source`/`_target` and one aggregated measure; config supports source/target filters and row limit.
- Dependencies: `ChartSource`/`SQLChartLoader`, `inFilter`, TP iterators.
- Integration role: data acquisition and aggregation layer for `Sankey`.
- Risks: `limit` truncates aggregated links by value descending before node construction, so the displayed graph can omit smaller but structurally important paths. Nodes are deduced only from returned links.
- Study notes: null source/target values are normalized to `'(null)'`, making them visible graph nodes rather than dropped rows.
