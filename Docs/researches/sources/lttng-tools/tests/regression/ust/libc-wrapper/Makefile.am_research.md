# Research: sources/lttng-tools/tests/regression/ust/libc-wrapper/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/libc-wrapper/Makefile.am`
- Purpose: builds a program linked with `-llttng-ust-libc-wrapper` and packages the Python test.
- Important symbols/configuration: `prog` links `UST_LIBS` plus the libc-wrapper instrumentation library.
- Dependencies/integration: the wrapper library is the actual feature under test; `prog.c` only exercises allocations.
- Risks/study notes: this is a linkage/instrumentation test more than an application logic test.
