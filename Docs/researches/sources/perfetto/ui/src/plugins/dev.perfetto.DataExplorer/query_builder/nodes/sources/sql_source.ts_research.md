# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/sql_source.ts`
- Purpose: freeform SQL source node with optional secondary query dependencies (`$input_N`) and manual/auto execution semantics.
- Important symbols: inner `SqlEditor` component; `stripCommentsAndStrings` and `validateStatementStructure` guard allowed SQL shape; `secondaryInputs` is unbounded and names ports `$input_0`, `$input_1`, ...; `onQueryExecuted` updates discovered columns and notifies downstream; `getStructuredQuery` packages SQL text, dependency queries, and last-known column names into `StructuredQueryBuilder.fromSql`; `findDependencies` regex-scans `$name` references.
- Dependencies: Mithril, `Editor`, `notifyNextNodes`, `StructuredQueryBuilder`, `setValidationError`, query-node types, and doc/detail widgets.
- Integration role: escape hatch source for custom SQL, plus composition point that can reference other graph nodes as SQL subqueries via dependency aliases.
- Risks: statement validation is syntactic and regex-based, so it is intentionally shallow; column discovery depends on last execution and is cleared on edits to avoid stale schemas; `findDependencies` detects all `$ident` tokens without SQL parsing, so false positives in unsupported contexts are possible.
- Study notes: this node forces `autoExecute` default to `false`, unlike many graph nodes, reflecting that query text changes should not run implicitly.
