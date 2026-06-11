# Research: sources/perfetto/src/trace_processor/util/symbolizer/breakpad_symbolizer.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_symbolizer.cc`
Purpose: adapts `BreakpadParser` to the generic `Symbolizer` interface.

Important symbols/configuration: `MakeFilePath` computes `<symbol_dir>/<HEX_BUILD_ID>.breakpad` using OS-specific separators. `Symbolize` hex-encodes the raw build ID bytes with `base::ToHex`, short-circuits empty build IDs, records `SymbolPathAttempt`s, parses the breakpad file, then emits one `SymbolizedFrame` per requested address, optionally enriched with source file/line.

Dependencies/integration: depends on `BreakpadParser`, `Symbolizer` API, and `base::FileExists`. Used by `symbolize_database` and trace enrichment.

Risks/study notes: whole-file parse happens per `Symbolize` call; no cache is visible. Missing symbol data for a found file still yields a `frames` entry per address, but possibly empty function names. `file_path_for_testing_` bypasses build-ID-derived lookup entirely.
