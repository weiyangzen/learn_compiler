# Research: sources/perfetto/src/trace_processor/sqlite/sqlite_vtable_benchmark.cc

Source group: `group-007536-20a13822a9a8`
Grouped report: `Docs/researches/groups/group-007536-20a13822a9a8_research.md`

## `sources/perfetto/src/trace_processor/sqlite/sqlite_vtable_benchmark.cc`
- Purpose: microbenchmark for SQLite virtual table overhead under an intentionally idealized vtable implementation.
- Important symbols/configuration: `IsBenchmarkFunctionalOnly`, argument shapers `SizeBenchmarkArgs`/`BenchmarkArgs`, `VtabContext`, `BenchmarkCursor`, `CreateDbAndRegisterVtable`, and benchmarks `BM_SqliteStepAndResult` and `BM_SqliteCountOne`.
- Dependencies: Google Benchmark, SQLite, `ScopedDb/ScopedStmt`, and Perfetto logging/compiler annotations.
- Integration role: measures upper-bound vtable path costs such as stepping and column extraction, not real trace-processor table behavior.
- Risks: benchmark is synthetic and may overstate achievable production performance because it uses prefilled batches and minimal logic. Environment variable `BENCHMARK_FUNCTIONAL_TEST_ONLY` changes the workload dramatically.
- Study notes: useful for understanding expected overheads of `xNext`/`xColumn` interaction and why batch-oriented implementations matter.
