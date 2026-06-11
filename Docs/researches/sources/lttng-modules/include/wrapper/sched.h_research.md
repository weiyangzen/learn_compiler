# Research: sources/lttng-modules/include/wrapper/sched.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/sched.h`
Scheduler-state compatibility wrapper. It normalizes task state access and “is running” checks across the `task->__state` transition.
Symbols are `lttng_get_task_state` and `lttng_task_is_running`. Risk is semantic drift if task-state definitions change again in future kernels.
