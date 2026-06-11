# Research: sources/lttng-tools/tests/regression/ust/low-throughput/Makefile.am

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/low-throughput/Makefile.am`
- Purpose: builds a slow event generator and packages `test_low_throughput`.
- Important symbols/configuration: `gen-events` built from `main.c`, `tp.c`, `tp.h`; standard out-of-tree copy hooks.
- Dependencies/integration: small compiled fixture plus external test script.
- Risks/study notes: no unusual build logic.
