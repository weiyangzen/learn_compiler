# Research: sources/lttng-tools/tests/unit/test_scheduler.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_scheduler.cpp`
- Purpose: exercises the C++ scheduling subsystem for one-shot tasks, periodic tasks, self-canceling periodic tasks, and the threaded `task_executor`.
- Important symbols: `lttng::scheduling::scheduler`, `task`, `periodic_task`, `schedule()`, `tick()`, `duration_ns`, `task_executor`.
- Dependencies: scheduler/task-executor headers, chrono, shared pointers, thread sleep.
- Integration role: defines expected semantics for deadline execution, no immediate run on schedule, ordered execution, periodic rescheduling, cancelation, and executor-driven background ticking.
- Risks/study notes: mixes deterministic manual ticking with real-time executor behavior. The executor test busy-waits on `canceled()`, so failures could look like hangs if internals regress badly.
