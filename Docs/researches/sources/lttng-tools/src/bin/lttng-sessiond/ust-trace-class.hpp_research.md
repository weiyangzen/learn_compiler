# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-trace-class.hpp`
- Purpose: declares the abstract UST trace-class base shared by per-UID and per-PID modes.
- Important symbols: `locked_ref` RAII lock handle, `add_channel()`, `channel()`, `remove_channel()`, enum registration/lookup, `regenerate_metadata()`, packet-header accessor, and many exposed metadata/consumer state fields.
- Dependencies/integration: extends generic `trace::trace_class`; public `_lock`, metadata counters, and metadata key/closed flags are part of cross-module orchestration.
- Risks/study notes: the header exposes a large amount of mutable internal state, so callers rely on convention and comments for synchronization; comments also define lock nesting rules and the dual-output metadata behavior for shm-path tracing.
