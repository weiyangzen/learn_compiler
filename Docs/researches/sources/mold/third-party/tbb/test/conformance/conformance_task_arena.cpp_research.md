# Research: sources/mold/third-party/tbb/test/conformance/conformance_task_arena.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_task_arena.cpp`
Purpose: exercises `task_arena`, `this_task_arena`, and `task_scheduler_observer` interfaces, including current-thread index, enqueue/execute, attach, isolate, observer callbacks, task-handle enqueueing, and exception propagation. Important symbols are `conformance_observer`, `task_arena::attach`, and the task-handle tests shared with `task_group`.
Dependencies/integration: uses `common/test.h`, `common/utils.h`, `parallel_for.h`, ETS, and observer APIs; it covers scheduler-facing behavior rather than pure algorithm correctness. Risks/study notes: the `"Arena interfaces"` test assumes `task_arena(1,1)` yields `max_concurrency()==2` inside enqueued work, so reader should understand reserved-for-masters semantics; task-handle tests intentionally use non-atomic flags to let TSAN detect implementation mistakes.
