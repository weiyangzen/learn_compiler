# Research: sources/lttng-modules/src/lttng-context-vgid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vgid.c`
- Purpose: exports real group ID translated in the current user namespace.
- Important symbols: `vgid_record`, `vgid_get_value`.
- Dependencies/integration: namespaced counterpart to `gid`.
- Risks/study notes: same generic context registration pattern.
