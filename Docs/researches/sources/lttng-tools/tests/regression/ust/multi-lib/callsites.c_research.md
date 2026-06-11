# Research: sources/lttng-tools/tests/regression/ust/multi-lib/callsites.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/callsites.c`
- Purpose: provides a dynamically linked tracepoint callsite library that emits `multi:tp` with a compile-time-selected value.
- Important symbols: defines `TRACEPOINT_DEFINE` and `TRACEPOINT_PROBE_DYNAMIC_LINKAGE`; `VALUE` defaults to `-1` but is overridden by the build for `libcallsites_1/2`; exported `call_tracepoint()` emits the event.
- Dependencies/integration: includes both `callsites.h` and `probes.h`, bridging callsites to provider implementations loaded elsewhere.
- Risks/study notes: dynamic-linkage tracepoint mode is the core behavior under test here.
