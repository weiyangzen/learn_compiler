# Research: sources/perfetto/ui/src/components/widgets/charts/cdf_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/cdf_loader.ts`
- Purpose: SQL-backed loader for cumulative distribution function line charts.
- Important symbols/config: `SQLCdfLoader` requests sorted point values, optionally broken down by series, then `parseCdfResult()` computes cumulative percentages in JS.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, `LineChartData`.
- Integration role: hybrid loader: SQL handles filtering/sorting/optional series split, JS handles CDF post-processing.
- Risks: CDF percentages are based on fetched points after `maxPointsPerSeries` limiting; very large capped datasets produce approximate rather than full CDFs. Empty series would yield division by zero if present, though parsing only emits series that have values.
- Study notes: when no series column is provided, the series name is hardcoded to `'CDF'`.
