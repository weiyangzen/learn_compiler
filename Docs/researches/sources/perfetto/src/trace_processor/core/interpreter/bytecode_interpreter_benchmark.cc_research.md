# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_benchmark.cc

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_interpreter_benchmark.cc`
- Purpose: benchmarks hot interpreter paths for equality filtering, `IN` filtering, and sorting over large synthetic columns.
- Important symbols: `BM_BytecodeInterpreter_LinearFilterEqUint32`, `...String`, `...InUint32`, `...InId`, `BM_FilterIn_IndexedBinarySearch`, `BM_FilterIn_IndexedLinearScan`, `BM_BytecodeInterpreter_SortUint32`, `...SortString`; helper `IndexedFilterInSetup`; env-gated `FilterInConstantSweepingArgs`.
- Dependencies: uses benchmark library, interpreter test utils to parse textual bytecode, dataframe column/storage types, `StringPool`, and random/sort helpers.
- Integration role: validates the empirical constants mentioned in implementation comments, especially the indexed `FilterIn` threshold between binary-search and linear-scan strategies.
- Risks: benchmarks embed raw textual register layouts and sentinel register `4294967295`, so they are brittle to instruction schema changes. Environment variables control whether the broad threshold sweep runs.
- Study notes: these benchmarks are a useful executable spec for expected register conventions and for why certain thresholds exist in `bytecode_interpreter_impl.h`.
