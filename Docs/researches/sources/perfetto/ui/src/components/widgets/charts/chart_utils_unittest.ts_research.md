# Research: sources/perfetto/ui/src/components/widgets/charts/chart_utils_unittest.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_utils_unittest.ts`
- Purpose: unit tests for `percentile()`.
- Important symbols/config: checks empty input, singletons, P0/P100, even/odd median behavior, interpolation, unsorted input, and immutability.
- Dependencies: `percentile`.
- Integration role: locks in interpolation semantics for bar-chart percentile aggregations and any other consumers.
- Risks: no tests for out-of-range percentiles or NaN-containing arrays.
- Study notes: current implementation is linear interpolation on sorted values, not nearest-rank.
