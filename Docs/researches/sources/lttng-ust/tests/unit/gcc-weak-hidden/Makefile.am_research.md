# Research: sources/lttng-ust/tests/unit/gcc-weak-hidden/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/gcc-weak-hidden/Makefile.am`
Purpose: build rules for weak-hidden symbol behavior test. Important configuration: shared library `libgcc-wh.la` with two CUs, test program linking both `libtap.a` and that library; deps: local helper C files. Integration role: validates toolchain/linker handling of weak hidden symbols across compile units and modules.
