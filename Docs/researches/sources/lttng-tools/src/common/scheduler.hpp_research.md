# Research: sources/lttng-tools/src/common/scheduler.hpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/scheduler.hpp`
- Purpose: header-only task scheduler built on a min-heap of deadlines, supporting one-shot tasks and automatically rescheduled periodic tasks.
- Important symbols: `absolute_time`, `duration_ns`, `task`, `periodic_task`, `scheduler`, `scheduler::schedule()`, `scheduler::tick()`, callback registration via `add_task_scheduled_callback()`, and internal `task_heap`.
- Dependencies: logging/format/macros, `vendor/optional.hpp`, STL atomics/chrono/mutex/shared_ptr/vector/function.
- Integration role: reusable scheduling primitive for components that want explicit “tick” driven execution rather than threads/timers hidden inside the scheduler.
- Risks/study notes: task callbacks run outside the scheduler mutex, which is the right scalability choice; periodic tasks reschedule from `_last_tick + period`, so missed deadlines drift rather than replaying multiple missed invocations; cancellation is cooperative and protected by each task’s own mutex.
