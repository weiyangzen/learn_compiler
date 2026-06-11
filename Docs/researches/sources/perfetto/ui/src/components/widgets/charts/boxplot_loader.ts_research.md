# Research: sources/perfetto/ui/src/components/widgets/charts/boxplot_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/boxplot_loader.ts`
- Purpose: SQL loader that approximates quartiles in SQLite using window functions and conditional aggregation.
- Important symbols/config: `SQLBoxplotLoader.use()` builds `_src/_stats/_ranked/_quartiles` CTEs; categories are sorted by median descending; default limit is 20.
- Dependencies: `QuerySlot`, `Engine`, TP iterators, `validateColumnName`.
- Integration role: computes boxplot summary stats directly in SQL for chart consumption.
- Risks: quartiles are rank-based approximations (`CAST((_cnt + 1) * p AS INT)`) rather than continuous interpolation; results may differ from statistical packages. Loader does not expose filters beyond limit.
- Study notes: values are cast to `REAL` and categories to `TEXT`, making the output insensitive to original SQL types.
