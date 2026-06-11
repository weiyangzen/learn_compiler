# Research: sources/lttng-tools/src/common/task-executor.cpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/task-executor.cpp`
Implements `lttng::scheduling::task_executor`, a background thread that drives a `scheduler` using an `eventfd`, `timerfd`, and `poller`. Constructor registers a scheduler callback that wakes the thread on newly scheduled tasks, arms poller callbacks for both wake sources, starts the thread, and waits for launch completion.
Important behavior: `_run()` registers the thread with URCU, sets a thread name, waits forever in the poller, calls `_scheduler.tick(now)`, and arms `_wake_timerfd` for the next deadline. `stop()` flips `_is_active`, wakes the thread, and joins.
Integration role is the runtime bridge between scheduling decisions and kernel wait primitives. Risks: callback/poller/thread interactions are subtle, wakeups are level-triggered through eventfd/timerfd semantics, and scheduler callback lifetime must not outlive the executor.
