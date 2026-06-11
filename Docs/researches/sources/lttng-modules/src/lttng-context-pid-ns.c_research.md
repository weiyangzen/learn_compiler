# Research: sources/lttng-modules/src/lttng-context-pid-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-pid-ns.c`
- Purpose: records active PID namespace inode number.
- Important symbols: `pid_ns_record`, `pid_ns_get_value`, `task_active_pid_ns(current)`.
- Dependencies/integration: compiled only under `CONFIG_PID_NS`.
- Risks/study notes: unlike other namespace contexts it does not use `nsproxy`, because PID namespace semantics differ for current vs child namespace selection.
