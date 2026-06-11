# Research: sources/lttng-tools/tests/regression/ust/low-throughput/tp.h

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/low-throughput/tp.h`
- Purpose: declares provider `tp` with a single `slow` event carrying a counter and thread-name string.
- Important symbols: fields `counter` and `th_name`.
- Dependencies/integration: event schema matches the minute-based generator in `main.c`.
- Risks/study notes: minimal header, useful for studying a very simple tracepoint declaration.
