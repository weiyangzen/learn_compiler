# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-uid.hpp`
- Purpose: declares the per-UID trace-class specialization.
- Important symbols: constructor parameters include `tracing_uid`; private state is just `_tracing_uid`.
- Dependencies/integration: fits the same base-class API as the per-PID specialization.
- Risks/study notes: the small surface emphasizes that most behavior lives in the common `ust::trace_class` base.
