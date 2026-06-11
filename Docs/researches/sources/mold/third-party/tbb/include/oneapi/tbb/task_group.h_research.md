# Research: sources/mold/third-party/tbb/include/oneapi/tbb/task_group.h

Source group: `group-007404-e30d4d032a59`
Grouped report: `Docs/researches/groups/group-007404-e30d4d032a59_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/task_group.h`
Implements task grouping, waiting, cancellation propagation, and context management. Important symbols are `task_group_context`, `task_group_base`, `task_group`, optional `isolated_task_group`, task wrappers (`function_task`, `function_stack_task`), and statuses `complete/canceled/not_complete`. Depends on task internals, wait-tree/context machinery, small-object allocation, profiling, exception helpers, and runtime `r1` context APIs. Integration role: central user API for ad hoc task spawning with cancellation-aware waits; also provides contexts used by algorithms. Risks/study notes: `task_group_context` has strict size/layout constraints for ABI; missing `wait()` triggers destructor cleanup and may throw `missing_wait`; proxy-context path is subtle.
