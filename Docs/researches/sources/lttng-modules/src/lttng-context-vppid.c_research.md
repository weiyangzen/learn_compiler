# Research: sources/lttng-modules/src/lttng-context-vppid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vppid.c`
- Purpose: records parent process virtual PID.
- Important symbols: `vppid_record`, `vppid_get_value`, `rcu_dereference(current->real_parent)`, `task_tgid_vnr(parent)`.
- Dependencies/integration: combines RCU parent lookup with current-task namespace-based virtual translation.
- Risks/study notes: same future RCU-tracing recursion caveat as `ppid`; returns `0` if current `nsproxy` is absent.
