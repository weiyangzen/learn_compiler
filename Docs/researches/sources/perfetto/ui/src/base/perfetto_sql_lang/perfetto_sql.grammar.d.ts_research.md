# Research: sources/perfetto/ui/src/base/perfetto_sql_lang/perfetto_sql.grammar.d.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/perfetto_sql_lang/perfetto_sql.grammar.d.ts`
Purpose: declaration shim for Vite-generated Lezer grammar modules. Important symbols: exported `parser: LRParser`. Integration role: lets TypeScript typecheck imports of `*.grammar` modules compiled at build time. Risk: runtime/build correctness depends on the Vite Lezer plugin, not on this file.
