# Research: sources/perfetto/ui/src/bigtrace/query/sql_tables.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/query/sql_tables.ts`
Lightweight `SqlModules` implementation that fetches `stdlib_docs.json` and converts it into simple module/table/type objects without needing a live `Trace`. Key classes are `SimpleSqlColumn`, `SimpleSqlTable`, `SimpleSqlModule`, `SimpleSqlModules`, and singleton `SqlTablesLoader`; it intentionally avoids Zod parsing for CSP reasons. Risks: raw JSON is trusted structurally, `getTableColumns()` is stubbed empty, and type parsing failures surface through `unwrapResult()`.
