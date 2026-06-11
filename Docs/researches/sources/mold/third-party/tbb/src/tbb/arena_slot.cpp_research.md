# Research: sources/mold/third-party/tbb/src/tbb/arena_slot.cpp

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/src/tbb/arena_slot.cpp`
- Purpose: implements local-task-pool pop and steal operations for an arena slot, including isolation/proxy handling and hole compaction behavior.
- Important symbols/configuration: `get_task_impl`, `get_task`, `steal_task`.
- Dependencies/integration role: used by worker-local scheduling and thief paths; interacts with `task_proxy`, `execution_data_ext`, and `arena::advertise_new_work`.
- Risks/study notes: correctness depends on careful head/tail memory ordering and lock-state transitions; the `__TBB_PREFETCHING` block references `victim_slot`, which is not visible here and looks risky if that macro is enabled.
