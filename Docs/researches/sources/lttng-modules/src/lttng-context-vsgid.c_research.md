# Research: sources/lttng-modules/src/lttng-context-vsgid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vsgid.c`
- Purpose: exports saved set-group-ID translated in the current user namespace.
- Important symbols: `vsgid_record`, `vsgid_get_value`.
- Dependencies/integration: namespaced companion of `sgid`.
- Risks/study notes: semantically identical structure to other `v*gid` files.
