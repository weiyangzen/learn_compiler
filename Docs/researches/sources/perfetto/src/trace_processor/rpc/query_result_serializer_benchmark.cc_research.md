# Research: sources/perfetto/src/trace_processor/rpc/query_result_serializer_benchmark.cc

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/rpc/query_result_serializer_benchmark.cc`
Purpose: benchmarks serializer throughput on mixed and string-heavy query workloads. Important symbols are `BenchmarkArgs`, `BM_QueryResultSerializer_Mixed`, `BM_QueryResultSerializer_Strings`, and the functional-only mode controlled by `BENCHMARK_FUNCTIONAL_TEST_ONLY`. Integration role is performance regression tracking for RPC result transport. Risks/study: benchmark queries rely on `__intrinsic_window` virtual tables and are microbenchmarks, not end-to-end server measurements.
