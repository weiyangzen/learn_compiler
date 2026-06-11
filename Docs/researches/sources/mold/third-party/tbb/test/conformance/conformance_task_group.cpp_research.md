# Research: sources/mold/third-party/tbb/test/conformance/conformance_task_group.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_task_group.cpp`
Purpose: validates deferred `task_handle` lifecycle, emptiness/comparison semantics, single-execution behavior, wait blocking, exception propagation, and preservation of externally supplied `task_group_context`. Important symbols are `tg.defer`, `run`, `run_and_wait`, `accept_task_group_context::SelfRunner`, and the cancellation test harness.
Dependencies/integration: uses `task_group`, `task_arena`, `global_control`, `spin_barrier`, and utility wait/spin helpers; it complements the task-arena tests by focusing on task-handle API contract. Risks/study notes: several tests rely on worker starvation via `max_allowed_parallelism=1` plus explicit arena placement to avoid deadlock, so the scheduling setup is part of the behavior under test, not incidental.
