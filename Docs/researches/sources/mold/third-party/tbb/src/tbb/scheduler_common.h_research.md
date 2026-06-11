# Research: sources/mold/third-party/tbb/src/tbb/scheduler_common.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/scheduler_common.h`
- Purpose: central internal scheduler header shared across dispatcher/arena/task/context code. It defines common types, helpers, pause/backoff logic, exception plumbing, task metadata accessors, and resumable-task scaffolding.
- Important symbols/config: `scheduler_mutex_type`, `execution_data_ext`, `task_accessor`, `context_guard_helper`, `prolonged_pause`, `stealing_loop_backoff`, global cancellation-propagation epoch/mutex declarations, `tbb_exception_ptr`, poison helpers, `suspend_point_type`, and `task_dispatcher` declaration with its core fields.
- Dependencies/integration/risk: heavily depends on TBB task/context/machine/governor/co-routine internals and ITT. This is a high-fanout hub: task execution, isolation, critical tasks, resumable stacks, cancellation, and allocator helpers all flow through here. Risk is architectural coupling: many ABI-relevant layout/details (`task_dispatcher`, `task_accessor` using reserved task bytes, suspend stack states) are assumed across multiple translation units.
