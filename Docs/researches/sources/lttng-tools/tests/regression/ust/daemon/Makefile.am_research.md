# Research: sources/lttng-tools/tests/regression/ust/daemon/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/daemon/Makefile.am`
- Purpose: builds a UST test program that calls `daemon()` and packages the matching Python test.
- Important symbols/configuration: `daemon` links with `-llttng-ust-fork`, indicating the test depends on UST fork/daemon handling; warnings are relaxed for tracepoint headers.
- Dependencies/integration: compiled from `daemon.c` and `ust_tests_daemon.h`, with out-of-tree test script copying.
- Risks/study notes: linking `lttng-ust-fork` is the notable ABI/runtime dependency; without it, post-daemon behavior could differ.
