# Research: sources/lttng-modules/src/lttng-context-ppid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-ppid.c`
- Purpose: records parent process TGID.
- Important symbols: `ppid_record`, `ppid_get_value`, `task_tgid_nr(current->real_parent)` under `rcu_read_lock()`.
- Dependencies/integration: requires RCU protection around `real_parent`.
- Risks/study notes: comment explicitly calls out future recursion problems if RCU itself becomes instrumented; current implementation is correct but tracing-sensitive.
