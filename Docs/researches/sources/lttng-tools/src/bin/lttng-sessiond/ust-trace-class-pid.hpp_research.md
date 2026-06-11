# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class-pid.hpp`
- Purpose: declares the per-PID trace-class specialization.
- Important symbols: stored app-derived fields are `_tracer_patch_level_version`, `_vpid`, `_procname`, `_app_creation_time`.
- Dependencies/integration: constructor requires a `ust::app` object to seed environment metadata.
- Risks/study notes: immutable captured fields indicate the class models the first app registration snapshot rather than a mutable per-process view.
