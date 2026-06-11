# Research: sources/perfetto/ui/src/components/widgets/charts/histogram.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/histogram.ts`
- Purpose: histogram widget with optional brush selection, bucket highlighting, NULL bar support, and theme-palette-based per-bucket coloring.
- Important symbols/config: `HistogramAttrs` includes selection range, `bucketColor` callback, log Y scale, dimension/value formatters. `resolveBucketColors()` replaces sentinel palette indices with actual theme colors.
- Dependencies: `EChartView`, `buildChartOption`, `SELECTION_COLOR`, histogram loader types.
- Integration role: rendering layer for both in-memory and SQL histogram loaders.
- Risks: brush selection maps category indices back to numeric bucket boundaries only for regular buckets; NULL bar is displayed but not brush-selectable. Theme palette indexing uses mutation of `itemStyle`.
- Study notes: tooltip percentages include `nullCount` in the denominator, so regular bucket percentages are percentages of total including nulls.
