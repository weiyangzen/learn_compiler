# Research: sources/lttng-ust/tests/regression/abi0-conflict/libone.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/libone.c`
Purpose: helper library explicitly linked against ABI1. Important symbols: `libone_dummy()` calling `lttng_ust_after_setns()`, `libone()` printing a message; deps: `<lttng/ust-fork.h>`. Integration role: ensures the process genuinely links against liblttng-ust.so.1 in indirect-dependency test cases; study note: the dummy call is the real linkage anchor.
