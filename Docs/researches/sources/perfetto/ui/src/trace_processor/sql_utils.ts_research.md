# Research: sources/perfetto/ui/src/trace_processor/sql_utils.ts

Source group: `group-007606-4ee9e9a2be54`
Grouped report: `Docs/researches/groups/group-007606-4ee9e9a2be54_research.md`

## `sources/perfetto/ui/src/trace_processor/sql_utils.ts`
- Purpose: Miscellaneous SQL helper layer for query suffix construction, SQL value rendering/escaping, nullable-number normalization, and disposable creation of temp tables/views/indexes.
- Important symbols/config: `constraintsToQuerySuffix`, `sqlValueToReadableString`, `sqlValueToSqliteString`, `createPerfettoTable/View/Index`, standard `createTable/View/Index`, `createVirtualTable`, `DisposableSqlEntity`.
- Dependencies/integration/risk: Depends on `Engine.query/tryQuery`, `sqliteString`, and async disposal conventions. Risks: `limit` is omitted when falsy, temporary names use `Math.random()`, and blob values cannot be serialized back into SQL.
