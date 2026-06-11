# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/ids.ts`
- Purpose: centralizes stable IDs/labels for pivot columns and aggregations.
- Key symbols: `pivotId()`, `aggregationId()`, `aggregationLabel()`.
- Integration: IDs are used as row keys, alias mapping, sort identity, and collision prevention when expanding higher-level aggregations.
- Risks / study notes: the important design point is that aggregation IDs always include the source column, preventing `count(1)` vs `count(dur)` collisions.
