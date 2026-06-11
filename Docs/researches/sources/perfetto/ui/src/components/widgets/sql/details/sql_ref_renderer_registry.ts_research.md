# Research: sources/perfetto/ui/src/components/widgets/sql/details/sql_ref_renderer_registry.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/details/sql_ref_renderer_registry.ts`
- Purpose: minimal registry and typed helper for SQL-id renderers used by details views and widget reference resolution.
- Key symbols: `createSqlIdRefRenderer<Data>()` and mutable `sqlIdRegistry`.
- Integration: feature modules register handlers by table name, and `Details`/other consumers use the registry for fetch+render indirection.
- Risks / study notes: registry is global mutable state with no duplicate-key protection; typing is enforced only at helper creation time, not at registry lookup boundaries.
