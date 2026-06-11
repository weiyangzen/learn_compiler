# Research: sources/perfetto/src/trace_processor/importers/common/sched_event_state.h

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/sched_event_state.h`
Provides a minimal per-CPU pending sched state container. `PendingSchedInfo` keeps the last open sched slice row index and copied `next_*` fields from the preceding `sched_switch`; `GetPendingSchedInfoForCpu` resizes on demand. Integration role is shared transient state for parsers tracking sched-switch continuity. Risk is mostly semantic: callers must interpret `max()` sentinels correctly.
