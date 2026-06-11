# Research: sources/perfetto/ui/src/bigtrace/query/table_list.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/table_list.ts`
UI for browsing/searching stdlib tables and generating starter queries. `TableList` uses `FuzzyFinder`, `Accordion`, `CopyToClipboardButton`, and helper `includeStatement()`/`generateQuery()` to render table metadata, include statements, columns, and “run query” actions. Integration is with `sqlTablesLoader` output and `QueryPage.onQueryTable`; risk is query generation being naive (`SELECT ... LIMIT 1000`) and no function/macro coverage.
