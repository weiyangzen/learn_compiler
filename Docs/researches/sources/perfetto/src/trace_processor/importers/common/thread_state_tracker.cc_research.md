# Research: sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.cc

Source group: `group-007504-e24be2ffc129`
Grouped report: `Docs/researches/groups/group-007504-e24be2ffc129_research.md`

## `sources/perfetto/src/trace_processor/importers/common/thread_state_tracker.cc`
Implements derivation of `thread_state` rows from sched-switch, waking, new-task, blocked-reason, and direct state-change events. Key logic: `PushSchedSwitchEvent` closes/open states for prev/next threads, `PushWakingEvent` turns blocked threads runnable or records spurious wakeups, `AddOpenState` populates running/runnable/blocked rows and links wakers when possible, and `PushBlockedReason` backfills the latest blocked row. Dependencies include `ProcessTracker`, `CpuTracker`, `StatsTracker`, and `ThreadStateTable`. Risks center on state-machine correctness under data loss, forced migration, and swapper suppression.
