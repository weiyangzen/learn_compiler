# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser.cc

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/perfetto_sql_parser.cc`
- Purpose: main PerfettoSQL parser implementation built on syntaqlite, converting statements into typed parser output while preserving macro-expansion-aware source tracebacks.
- Important symbols/flow: `SpanText`; `BuildArgDefs` and `BuildReturnType`; `MacroRewriteBuilder` reconstructs nested `SqlSource::Rewriter` trees from flat syntaqlite rewrite records; `ParseCreateTable/View/Function/DelegatingFunction/Index/Macro/Include/DropIndex`; `PerfettoSqlParser::Impl` owns the syntaqlite parser and macro lookup bridge; `Impl::LookupMacro` first tries `IntrinsicMacroExpander`, then user macro registry with `$param` passthrough.
- Dependencies: syntaqlite parser/dialect, `SqlSource`, `function_util`, `sql_argument`, base status/hash/string helpers.
- Integration role: central frontend for PerfettoSQL source ingestion, statement splitting, macro expansion, and statement classification into engine-level actions.
- Risks/study notes: macro error/source mapping logic is complex and offset-sensitive; it relies on syntaqlite invariants about rewrite ordering and statement-relative offsets; JOINID type hints are stripped by truncating at `(` before type lookup; non-Perfetto statements fall through as generic `SqliteSql`, so callers must decide how to execute or reject them.
