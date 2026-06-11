# Research: sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo.h`
- Purpose: declares provider `ust_tests_demo` with start/done scalar events.
- Important symbols: events `starting` and `done`, each carrying `int value`, both annotated with `TRACE_CRIT`.
- Dependencies/integration: used by demo linkage variants and event-content validation.
- Risks/study notes: simple schema, but loglevel metadata is part of what different linkage modes must preserve.
