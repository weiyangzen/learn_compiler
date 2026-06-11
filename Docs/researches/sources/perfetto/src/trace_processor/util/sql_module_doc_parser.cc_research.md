# Research: sources/perfetto/src/trace_processor/util/sql_module_doc_parser.cc

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser.cc`
- Purpose: parses Perfetto stdlib SQL modules with Syntaqlite and extracts documentation metadata for tables, views, functions, and macros by correlating AST nodes with attached comments.
- Important symbols: `StripCommentPrefix`, `JoinLineComments`, and `LastBlockStart` normalize statement/field comments; templated `ExtractArgDefList` powers both `ExtractColumns` and `ExtractArgs`; `ExtractMacroArgs`, `GetReturnDescription`, and `ParseStdlibModule` implement object-specific extraction.
- Dependencies: tightly coupled to `syntaqlite_perfetto` AST/node/token/comment APIs, base string utilities, and the data structs from the paired header.
- Integration role: documentation-generation helper for Perfetto SQL stdlib, turning SQL source plus comments into structured metadata while preserving non-fatal parse errors in `ParsedModule::errors`.
- Risks: comment association is heuristic-heavy and tied to current token offsets/layer semantics; `IsInternal` exposes only a leading-underscore rule; parse errors are accumulated and skipped, so callers must inspect `errors` to detect partial results; there is no visible bounds/error checking around many AST downcasts beyond null checks.
- Study notes: statement descriptions intentionally use only the last contiguous line-comment block before `CREATE` to avoid treating license headers as docs. Return descriptions are extracted differently for functions versus macros because macros expose only a text span, not a dedicated return-type node.
