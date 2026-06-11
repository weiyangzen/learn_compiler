# Research: sources/lttng-modules/src/lttng-context-pid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-pid.c`
- Purpose: records thread-group ID (`task_tgid_nr(current)`), i.e. process ID in host namespace.
- Important symbols: `pid_record`, `pid_get_value`.
- Dependencies/integration: typed as `pid_t`.
- Risks/study notes: compare with `tid`, `vpid`, and `vtid` to avoid confusing host-vs-virtual and process-vs-thread semantics.
