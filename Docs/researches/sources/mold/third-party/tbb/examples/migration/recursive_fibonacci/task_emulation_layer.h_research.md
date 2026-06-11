# Research: sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/task_emulation_layer.h

Source group: `group-007396-c7ed715b3c87`
Grouped report: `Docs/researches/groups/group-007396-c7ed715b3c87_research.md`

## `sources/mold/third-party/tbb/examples/migration/recursive_fibonacci/task_emulation_layer.h`
Purpose: emulates deprecated low-level TBB task APIs on top of `tbb::task_group`/`task_arena`. Important symbols: global `task_group_pool tg_pool`, abstract `base_task` with parent/reference counting, task-type state (`stack_based`, `allocated`, `recycled`), `allocate_continuation`, child helpers, `root_task`, `run_task`, `run_and_wait`. Dependencies/integration: foundation for both Fibonacci variants; relies on `this_task_arena::current_thread_index()` to pick a submitter task group. Risks/study notes: `tg_pool` is a static global with teardown waits; `current_thread_index()` assumptions may be fragile outside an arena; `base_task::operator()()` recursively invokes bypass tasks directly, which is semantically different from scheduler-mediated bypass and can deepen call stacks.
