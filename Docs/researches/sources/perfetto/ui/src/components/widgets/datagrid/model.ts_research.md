# Research: sources/perfetto/ui/src/components/widgets/datagrid/model.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/model.ts`
- Purpose: defines datagrid model types for columns, filters, aggregates, pivot grouping, and id-based tree expansion state.
- Key symbols: `AggregateFunction`, `Filter` union (`OpFilter`, `InFilter`, `NullFilter`), `Pivot` with `expandedGroups`/`collapsedGroups`, and `IdBasedTree` with `expandedIds`/`collapsedIds`.
- Integration: this is the contract consumed by SQL and in-memory datasources; comments document semantic precedence rules for expansion denylist vs allowlist and pivot/tree mutual exclusivity.
- Risks / study notes: `Model` is lower-level than datasource-specific models and depends on callers to respect invariants like “pivot and tree are mutually exclusive”; aggregate naming is mid-transition (`aggregate` comment says “Rename to summary”).
