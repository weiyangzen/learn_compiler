# Research: sources/lttng-tools/src/common/task-executor.hpp

Source group: `group-007336-3c12b2c48cb0`
Grouped report: `Docs/researches/groups/group-007336-3c12b2c48cb0_research.md`

## `sources/lttng-tools/src/common/task-executor.hpp`
Declares `task_executor` as a non-copyable, non-movable final class holding `scheduler&`, worker thread, atomic active flag, `eventfd`, `timerfd`, `poller`, and a launch waiter. Integration role is clear separation of scheduling execution from scheduling policy.
Study note: constructor/destructor imply ownership of the worker thread, and `stop()` is the only shutdown API.
