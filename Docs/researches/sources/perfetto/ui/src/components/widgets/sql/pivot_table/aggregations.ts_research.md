# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/aggregations.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/aggregations.ts`
- Purpose: defines pivot-table aggregation model and JS-side aggregation math for building/combining tree nodes.
- Key symbols: `Aggregation`, `BasicAggregation`, `expandAggregations()`, `basicAggregations`, `getAggregationValue()`.
- Integration: used by `PivotTableState` to expand non-associative `average` into SQL-pushable `sum` + `count`, and by `PivotTreeNode` to roll values up client-side.
- Risks / study notes: mixed numeric types often collapse to `null` except matching `number`/`bigint` pairs; `average` computes through JS `Number`, so bigint precision is lost.
