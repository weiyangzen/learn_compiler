# Research: sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.cc`
Purpose: parses Breakpad `.sym`/`.breakpad` text files into in-memory symbol, public symbol, file, and line-record tables.

Important symbols/configuration: `ParseFile` reads the whole file; `ParseFromString` validates the first `MODULE` record then walks lines and tries `FUNC`, `PUBLIC`, `FILE`, and unlabeled line records. Lookup APIs are `GetSymbol`, `GetPublicSymbol`, and `GetSourceLocation`, all using `std::upper_bound` over stored vectors.

Dependencies/integration: uses Perfetto file IO, `StringSplitter`, numeric conversion helpers, `DynamicStringWriter`, and `base::Status`. Consumed by `BreakpadSymbolizer`.

Risks/study notes: lookups assume records are appended in address order; the parser never sorts. `PUBLIC` range checking is heuristic (`+0xFFFF`) because breakpad public records lack sizes. Parsing is strict: any malformed recognized record aborts the whole file.
