# Research: sources/lttng-ust/tests/benchmark/bench.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/benchmark/bench.c`
Purpose: multithreaded benchmark loop measuring iterations over a small barrier-heavy work function, optionally including a tracepoint. Important symbols/config: `TRACING`, `do_stuff()`, `function()`, `test_go/test_stop`, CLI `nr_threads duration [-v]`; deps: pthreads, `urcu/compiler.h`, optional `ust_tests_benchmark.h`. Integration role: executable workload for throughput comparison of instrumented vs non-instrumented builds; risk/study note: synchronization is via plain volatile flags plus barriers rather than stronger primitives, so it is a coarse benchmark, not a correctness model.
