# Research: sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo2.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/linking/ust_tests_demo2.h`
- Purpose: declares the rich `ust_tests_demo2:loop` event used to validate field encoding under different linkage strategies.
- Important symbols: same broad field mix as the high-throughput `tp:tptest` schema; annotated with `TRACE_WARNING`.
- Dependencies/integration: central to payload validation in `test_linking.py`.
- Risks/study notes: because it exercises many field types, it doubles as a linkage-and-decoding regression input.
