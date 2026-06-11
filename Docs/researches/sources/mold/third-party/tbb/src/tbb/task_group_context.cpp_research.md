# Research: sources/mold/third-party/tbb/src/tbb/task_group_context.cpp

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/task_group_context.cpp`
- Purpose: task-group context lifecycle, binding, cancellation propagation, exception storage, and floating-point environment capture/copy.
- Important symbols/config: `tbb_exception_ptr::{allocate,destroy,throw_self}` and `task_group_context_impl::{initialize,destroy,bind_to,bind_to_impl,register_with,propagate_task_group_state,cancel_group_execution,reset,capture_fp_settings,copy_fp_settings}`.
- Dependencies/integration/risk: depends on scheduler globals from `scheduler_common.h`, `thread_data`, governor, ITT stack/task-group markers, and allocator helpers. Integration role is cross-thread cancellation and exception transport. Risk: propagation is intentionally optimized for the non-cancellation hot path, so correctness depends on epoch/mutex/list protocols; comments describe nontrivial races around late-bound descendants.
