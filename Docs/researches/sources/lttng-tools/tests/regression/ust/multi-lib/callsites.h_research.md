# Research: sources/lttng-tools/tests/regression/ust/multi-lib/callsites.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/multi-lib/callsites.h`
- Purpose: public header for the exported `call_tracepoint()` entry point in callsite libraries.
- Important symbols: `LTTNG_EXPORT void call_tracepoint(void);`
- Dependencies/integration: used both by the executable-with-callsites and by dynamically loaded callsite libraries.
- Risks/study notes: tiny but important ABI surface for the upgrade tests.
