# Research: sources/perfetto/ui/src/components/widgets/sql/table/query_builder_unittest.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/query_builder_unittest.ts`
- Purpose: regression coverage for SQL generation semantics and join deduplication.
- Important symbols: `normalise()` collapses whitespace for robust string comparison; tests cover basic select/filter/ordering, left vs inner joins, mixed join kinds, reused joins, nested joins, joined-column filters, multi-arg joins, and raw SQL expressions like `count()`.
- Dependencies/integration: uses `sqliteString` for quoted literals and `SourceTable` fixtures to reuse join definitions across assertions.
- Risks/study notes: tests explicitly document one debated behavior: identical join constraints with different `innerJoin` values currently create separate joins instead of upgrading/downgrading one join; no coverage here for `groupBy` or alias escaping.
