# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.cpp`
- Purpose: implements the per-PID flavor of UST trace classes.
- Important symbols: constructor snapshots app patchlevel, pid, procname, and registration time, then generates metadata under `_lock`; `buffering_scheme()` returns `LTTNG_BUFFER_PER_PID`.
- Dependencies/integration: extends `ust::trace_class` and enriches environment metadata via `accept(...)`.
- Risks/study notes: metadata regeneration depends on the initial app snapshot, not live app state; environment fields include both `tracer_buffering_id` and `vpid`, which are the same underlying pid here but serve different schema roles.
