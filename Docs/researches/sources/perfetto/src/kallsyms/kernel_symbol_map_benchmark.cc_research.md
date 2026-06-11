# Research: sources/perfetto/src/kallsyms/kernel_symbol_map_benchmark.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/kernel_symbol_map_benchmark.cc`
Purpose: benchmark harness for symbol-map load and lookup performance/memory tradeoffs. It sweeps token/symbol sparse-index sampling factors.

Important symbols/configuration: `BenchmarkArgs`, `IsBenchmarkFunctionalOnly`, `kExpectedSyms`, `BM_KallSymsFind`, `BM_KallSymsLoad`. It uses `BENCHMARK_FUNCTIONAL_TEST_ONLY` to avoid heavy data dependencies in CI and records memory usage in `state.counters["mem"]`.

Dependencies: Google Benchmark, test-data helpers, `KernelSymbolMap`. Integration role: tuning aid for compression/index parameters rather than functional runtime code. Risks/study notes: functional-only mode skips real parsing but still asserts lookup expectations conditionally, so it is more a smoke harness than a strict perf test in CI.
