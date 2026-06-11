# Research: sources/mold/third-party/tbb/test/tbb/test_arena_priorities.cpp

Source group: `group-007416-51a2e5cb0ac2`
Grouped report: `Docs/researches/groups/group-007416-51a2e5cb0ac2_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_arena_priorities.cpp`
Purpose: stresses scheduler priority handling across multiple arenas and initialization paths, checking that higher-priority arenas consume execution earlier when threads are saturated. Important symbols are the `arena_info` tuple, `allocate_and_construct_arena`, `submit_work`, `wait_work_completion`, and global execution log `g_task_info`.
Dependencies/integration: uses `task_arena`, `task_group`, `global_control`, `SpinBarrier`, and concurrency helpers; it tests real scheduling behavior rather than API shape. Risks/study notes: this is a complex, heuristic scheduler test with many assumptions about task epochs, implementation minimum concurrency, and work submission ordering, so it is more regression-oriented than specification-pure.
