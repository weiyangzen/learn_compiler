# Research: sources/perfetto/src/base/flat_set_benchmark.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/base/flat_set_benchmark.cc`
- Purpose: simple insert benchmark comparing `FlatSet`, `std::set`, and `std::unordered_set`.
- Important symbols/config: `GetRandData`, `BenchmarkArgs`, `BM_SetInsert`, and `BENCHMARK_FUNCTIONAL_TEST_ONLY` scaling.
- Dependencies/integration/risks/study notes: workload intentionally uses many duplicates (`kDistinctValues = 100`), so the benchmark measures a narrow insertion pattern rather than general set performance.
