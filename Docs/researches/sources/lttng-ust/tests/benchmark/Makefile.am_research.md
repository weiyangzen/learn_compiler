# Research: sources/lttng-ust/tests/benchmark/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/benchmark/Makefile.am`
Purpose: build rules for the microbenchmark pair. Important configuration: `bench1` without tracing, `bench2` with `-DTRACING`, both linked to `liblttng-ust.la`, helper scripts `test_benchmark` and `ptime`; deps: benchmark sources and library. Integration role: A/B benchmark harness to compare raw loop overhead vs tracepoint-enabled loop; risk/study note: benchmark meaning depends on compiler optimization and runtime tracing state, not just source structure.
