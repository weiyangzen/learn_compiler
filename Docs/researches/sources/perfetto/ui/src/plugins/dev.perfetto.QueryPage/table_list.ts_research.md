# Research: sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/table_list.ts

Source group: `group-007600-b1e90f2f9974`
Grouped report: `Docs/researches/groups/group-007600-b1e90f2f9974_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/table_list.ts`
- Purpose: searchable SQL table/module browser with accordion details, copy helpers, and one-click “query this table” generation.
- Important symbols: `TableList`, `TableContent`, `generateQuery()`, `FilteredTable`, fuzzy-highlight rendering via `FuzzyFinder`.
- Dependencies/integration: depends on `SqlModules`/`SqlTable`, `perfettoSqlTypeIcon()/perfettoSqlTypeToString()`, `CopyToClipboardButton`, `Accordion`, `TextInput`.
- Risks/study notes: fuzzy search is recreated on each render; generated queries always end with `LIMIT 1000` and optional `INCLUDE PERFETTO MODULE ...;`, which is good scaffolding but not context-aware.
