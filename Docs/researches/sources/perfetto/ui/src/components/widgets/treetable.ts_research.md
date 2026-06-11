# Research: sources/perfetto/ui/src/components/widgets/treetable.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/treetable.ts`
- Purpose: generic recursive Mithril tree table with collapsible rows.
- Important symbols: `ColumnDescriptor<T>`, `TreeTableAttrs<T>`, `collapsedPaths`, recursive `renderRows`, and path-based collapse helpers.
- Dependencies/integration: uses `classNames` and its paired SCSS; row identity defaults to `columns[0].getData(row)`.
- Risks/study notes: path keys are derived from displayed text, so duplicate sibling labels can collide and share collapse state; non-first columns always reset indentation to zero.
