# Research: sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/symbolize_database.h`
Purpose: public API for trace-wide native symbolization and reporting.

Important symbols/configuration: `SymbolizerConfig` partitions explicit search inputs into `index_symbol_paths`, `find_symbol_paths`, `symbol_files`, and `breakpad_paths`. Result types include `SuccessfulMapping`, `FailedMapping`, and `SymbolizerResult`, plus helper APIs `SymbolizeDatabase`, `FormatSymbolizationSummary`, `SymbolizeDatabaseAndLog`, and `GetPerfettoBinaryPath`.

Dependencies/integration: interface layer between enrichment/CLI code and lower-level symbolizers.

Risks/study notes: comments say `kSymbolizerNotAvailable` can mean llvm-symbolizer not found, but the visible implementation mainly uses it for missing configured paths; exact semantics depend on callers.
