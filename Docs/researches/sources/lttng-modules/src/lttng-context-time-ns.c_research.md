# Research: sources/lttng-modules/src/lttng-context-time-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-time-ns.c`
- Purpose: records time namespace inode number.
- Important symbols: `time_ns_record`, `time_ns_get_value`, `current->nsproxy->time_ns->ns.inum`.
- Dependencies/integration: compiled only for `CONFIG_TIME_NS`.
- Risks/study notes: follows the common namespace-context structure introduced later than the older namespace files.
