# Research: sources/lttng-tools/tests/regression/ust/low-throughput/main.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/low-throughput/main.c`
- Purpose: emits low-frequency events over a long period to test slow-path tracing behavior.
- Important symbols: worker thread `th_event_minute()` sleeps 60 seconds between iterations for 20 minutes and emits `"one"`, `"ten"`, and `"twenty"` markers according to minute count.
- Dependencies/integration: uses pthreads and the local `tp.h` provider.
- Risks/study notes: the runtime is intentionally very long, so the corresponding harness likely treats this as a specialized/slow regression path.
