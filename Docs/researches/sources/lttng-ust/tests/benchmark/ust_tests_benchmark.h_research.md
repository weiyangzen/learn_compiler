# Research: sources/lttng-ust/tests/benchmark/ust_tests_benchmark.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/benchmark/ust_tests_benchmark.h`
Purpose: benchmark tracepoint provider schema. Important symbols: provider `ust_tests_benchmark`, event `tpbench(int value)` with one integer field; deps: `<lttng/tracepoint.h>`. Integration role: minimal tracepoint definition used to isolate trace emission cost in the benchmark; risk/study note: intentionally tiny payload.
