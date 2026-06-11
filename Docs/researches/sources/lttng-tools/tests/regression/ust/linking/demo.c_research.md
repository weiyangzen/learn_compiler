# Research: sources/lttng-tools/tests/regression/ust/linking/demo.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/linking/demo.c`
- Purpose: common demo app that emits a fixed sequence of three providers’ events and payload values.
- Important symbols: emits `ust_tests_demo:starting`, five `ust_tests_demo2:loop`, `ust_tests_demo:done`, and `ust_tests_demo3:done`; optional delay comes from argv.
- Dependencies/integration: includes three provider headers and optionally enables `TRACEPOINT_PROBE_DYNAMIC_LINKAGE` when built for dynamic linkage tests.
- Risks/study notes: the fixed event order and payloads are what `test_linking.py` validates across linkage variants.
