# Research: sources/lttng-ust/tests/unit/gcc-weak-hidden/b.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/b.c`
Purpose: secondary compile unit in the main program defining weak hidden symbols and returning their addresses. Important symbols: weak hidden `testint`, `testptr`, `testsym_24_bytes`, functions `testfct_*`; deps: `b.h`. Integration role: provides intra-module comparison points against `main.c`; study note: object sizes vary intentionally to probe toolchain behavior.
