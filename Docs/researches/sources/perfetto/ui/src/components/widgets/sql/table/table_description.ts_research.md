# Research: sources/perfetto/ui/src/components/widgets/sql/table/table_description.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/table_description.ts`
- Purpose: separates raw table metadata from resolved UI-ready column descriptions.
- Important symbols: `DerivedColumn`, `ColumnDefinition`, `SqlTableDefinition`, and `SqlTableDescription`.
- Dependencies/integration: raw definitions are consumed by higher-level resolvers not shown here, then converted into `TableColumn[]` for `SqlTableState`.
- Risks/study notes: `DerivedColumn.source.joinOn` here is `Record<string, string>`, narrower than the richer `SqlColumn` join model used elsewhere; mutability differs (`readonly` on raw definitions, mutable fields on resolved description).
