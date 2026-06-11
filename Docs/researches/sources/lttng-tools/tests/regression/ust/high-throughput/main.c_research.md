# Research: sources/lttng-tools/tests/regression/ust/high-throughput/main.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/high-throughput/main.c`
- Purpose: emits one million `tp:tptest` events, optionally after a delay, to stress throughput and loss accounting.
- Important symbols: initializes a `SIGUSR1` handler with `SA_RESTART`; payload includes integers, network-order integers, arrays, sequences, strings, and floats/doubles.
- Dependencies/integration: provider defined in local `tp.h`; the event schema matches what later format/linking tests validate.
- Risks/study notes: the signal handler suggests interaction with external control during tracing. The loop is intentionally large and single-threaded.
