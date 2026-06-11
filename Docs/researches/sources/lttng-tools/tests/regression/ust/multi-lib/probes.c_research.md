# Research: sources/lttng-tools/tests/regression/ust/multi-lib/probes.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/probes.c`
- Purpose: probe-definition unit for the multi-lib provider set.
- Important symbols: `TRACEPOINT_CREATE_PROBES` with `probes.h`.
- Dependencies/integration: compiled many times into different libraries under different activation macros.
- Risks/study notes: the interesting variation is supplied by compile flags in `Makefile.am`, not by this file’s contents.
