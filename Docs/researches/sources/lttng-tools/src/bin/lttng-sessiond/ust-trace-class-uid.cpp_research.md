# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.cpp`
- Purpose: implements the per-UID flavor of UST trace classes.
- Important symbols: stores `_tracing_uid`, generates metadata during construction, and returns `LTTNG_BUFFER_PER_UID` from `buffering_scheme()`.
- Dependencies/integration: extends `ust::trace_class`; environment visitor adds only `tracer_buffering_id`.
- Risks/study notes: compared to per-PID, environment augmentation is intentionally smaller because process identity is not part of the shared-buffer key.
