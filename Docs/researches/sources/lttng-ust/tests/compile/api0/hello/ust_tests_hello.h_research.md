# Research: sources/lttng-ust/tests/compile/api0/hello/ust_tests_hello.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/hello/ust_tests_hello.h`
Purpose: API0 provider schema exercising a broad set of field macros, including nowrite, hex, network, sequences, floats, bool, and filter-only fields. Important symbols: event `tptest`, `tptest_sighandler`; deps: `<lttng/tracepoint.h>`, `stdbool.h`, `stddef.h`. Integration role: one of the most comprehensive legacy field-definition compile fixtures; risk/study note: this is the best visible reference for API0 field macro breadth.
