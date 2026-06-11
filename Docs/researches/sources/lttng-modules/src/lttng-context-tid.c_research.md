# Research: sources/lttng-modules/src/lttng-context-tid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-tid.c`
- Purpose: records host thread ID (`task_pid_nr(current)`).
- Important symbols: `tid_record`, `tid_get_value`.
- Dependencies/integration: standard `pid_t` context append.
- Risks/study notes: distinct from `pid`/`vpid`/`vtid`; useful to map exact thread rather than process group.
