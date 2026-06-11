# Research: sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/inline_dispatch.h

Source group: `group-007528-250a5c3fa7e3`
Grouped report: `Docs/researches/groups/group-007528-250a5c3fa7e3_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/syntaqlite/inline_dispatch.h`
Purpose: replaces dialect function-pointer dispatch in syntaqlite with direct macro-expanded calls into the Perfetto parser implementation. Important symbols: `SYNQ_PARSER_ALLOC/INIT/FINALIZE/FREE/FEED/TRACE` and `SYNQ_GET_TOKEN` all map generic dialect hooks to `SynqPerfetto*` functions; `SYNQ_PARSER_TRACE` compiles to a real Lemon trace hook only under `!NDEBUG`, otherwise a no-op expression. Dependencies/integration: included via the `SYNTAQLITE_INLINE_DIALECT_DISPATCH` define from `BUILD.gn`, so the generated `syntaqlite_perfetto.c` can inline dispatch on the parser hot path. Risks/study notes: the macro contract must exactly match what the generated parser expects; debug-only declaration of `SynqPerfettoParseTrace` is handled carefully here, so mismatched `NDEBUG` usage across translation units would be a subtle failure mode.
