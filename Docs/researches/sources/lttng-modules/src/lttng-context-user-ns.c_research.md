# Research: sources/lttng-modules/src/lttng-context-user-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-user-ns.c`
- Purpose: records current user namespace inode number.
- Important symbols: `user_ns_record`, `user_ns_get_value`, `current_user_ns()->ns.inum`.
- Dependencies/integration: compiled only under `CONFIG_USER_NS`.
- Risks/study notes: unlike many namespace contexts, it does not read through `nsproxy`.
