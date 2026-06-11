# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_test_utils.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_test_utils.h`
- Purpose: reusable test/benchmark support for interpreter bytecode parsing, fake filter fetchers, and quick dataframe-column construction.
- Important symbols: `Fetcher` test implementation of `ValueFetcher`, stringification helpers (`ValToString`, `OpToString`, `ResultToString`), `ParseBytecode`, `ParseBytecodeToVec`, `GetSpan`, and helpers like `CreateNonNullColumn`, `CreateSparseNullableColumn`, `CreateDenseNullableStringColumn`.
- Dependencies: uses instruction metadata arrays (`kOffsets`, `kNames`, `BytecodeVariant`), string utilities, dataframe types, `StringPool`, `BitVector`, `FlexVector`, and common type tags.
- Integration role: lets tests and benchmarks author bytecode in readable text form and synthesize realistic column/null-storage fixtures without constructing all internals manually.
- Risks: `ParseBytecode` only parses numeric field payloads by byte width and strips wrapper text heuristically, so it is tightly coupled to current string formatting conventions and instruction metadata order. `Fetcher` hardcodes `idx == 0`.
- Study notes: this file is the best guide to human-readable bytecode syntax and to how registers/handles are represented in tests.
