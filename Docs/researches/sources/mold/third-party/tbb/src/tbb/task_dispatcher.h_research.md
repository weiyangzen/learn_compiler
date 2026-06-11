# Research: sources/mold/third-party/tbb/src/tbb/task_dispatcher.h

Source group: `group-007407-26a2771110fc`
Grouped report: `Docs/researches/groups/group-007407-26a2771110fc_research.md`

## `sources/mold/third-party/tbb/src/tbb/task_dispatcher.h`
- Purpose: inline-heavy core of task dispatch, steal/receive logic, critical-task handling, mailbox extraction, and suspend-point execution.
- Important symbols/config: `get_self_recall_task`, `suspend_point_type::resume_task::execute`, `task_dispatcher::{get_inbox_or_critical_task,get_stream_or_critical_task,steal_or_get_critical,receive_or_steal_task,local_wait_for_all,get_critical_task,get_mailbox_task}` plus constructor/can_steal helpers.
- Dependencies/integration/risk: tightly coupled to `arena`, `arena_slot`, `mailbox`, `waiters`, `thread_control_monitor`, `global_control`, and ITT. This is the scheduler hot path: it drives local execution, remote stealing, observer notifications, exception capture/cancellation, and critical-task admission. Risk is high due to stateful interaction between `execution_data_ext`, isolation, idle mailbox state, resume tasks, and nested dispatch properties.
