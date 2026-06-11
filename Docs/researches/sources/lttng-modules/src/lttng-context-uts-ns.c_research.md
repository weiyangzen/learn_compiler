# Research: sources/lttng-modules/src/lttng-context-uts-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-uts-ns.c`
- Purpose: records UTS namespace inode number.
- Important symbols: `uts_ns_record`, `uts_ns_get_value`, `current->nsproxy->uts_ns->ns.inum`.
- Dependencies/integration: built only under `CONFIG_UTS_NS`.
- Risks/study notes: same zero-on-missing-`nsproxy` behavior as sibling namespace contexts.
