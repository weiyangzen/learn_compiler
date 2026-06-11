# Research: sources/systemtap/runtime/linux/namespaces.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/namespaces.h`
Purpose: helpers for querying task IDs and user IDs in target namespaces. Key symbols/deps: enums `PIDINFOTYPE` and `USERINFOTYPE`, `get_task_from_pid()`, `get_pid_namespace()`, `_stp_task_struct_valid()`, `from_target_pid_ns()`, `get_user_namespace()`, `from_target_user_ns()`, with `rcu_read_lock()` and reference counting via `get_task_struct`, `get_pid_ns`, `get_user_ns`. Integration/risk/study: used when probes need namespace-relative identity translation; correctness depends on RCU/lifetime discipline and on validating that an arbitrary pointer is a real task before deeper dereferences.
