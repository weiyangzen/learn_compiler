# Research: sources/lttng-modules/src/lttng-context-vtid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vtid.c`
- Purpose: records virtual thread ID (`task_pid_vnr(current)`).
- Important symbols: `vtid_record`, `vtid_get_value`.
- Dependencies/integration: writes `0` if `current->nsproxy` is unavailable during exit scheduling.
- Risks/study notes: thread-scoped virtual ID; compare carefully with `vpid`.
