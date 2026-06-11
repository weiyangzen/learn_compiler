# Research: sources/perfetto/ui/src/components/widgets/charts/chart_sql_source_unittest.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_sql_source_unittest.ts`
- Purpose: broad SQL-generation test suite for `ChartSource`.
- Important symbols/config: covers schema/column validation, aggregated queries, top-N-with-other, hierarchical per-group limiting, points queries, stride sampling, histogram queries, filters, aliases, and edge cases.
- Dependencies: `ChartSource`, config/schema types.
- Integration role: serves as the executable specification for generated SQL shapes and alias conventions relied upon by loader parsers.
- Risks: exact/substring SQL assertions are brittle to harmless formatting or aliasing refactors. Tests do not execute against SQLite/trace-processor, so semantic SQL validity is only indirectly checked.
- Study notes: coverage confirms intended behaviors like NULL-aware `in` handling being emitted through WHERE clauses and hierarchical queries using `_rank`.
