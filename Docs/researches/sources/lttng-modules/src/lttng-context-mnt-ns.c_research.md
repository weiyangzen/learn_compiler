# Research: sources/lttng-modules/src/lttng-context-mnt-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-mnt-ns.c`
- Purpose: records mount namespace inode number.
- Important symbols: `mnt_ns_record`, `mnt_ns_get_value`, `current->nsproxy->mnt_ns->ns.inum`.
- Dependencies/integration: omitted when `LTTNG_MNT_NS_MISSING_HEADER` is defined; includes internal kernel header `<../fs/mount.h>`.
- Risks/study notes: dependency on non-exported kernel internals explains the compile-time guard and portability sensitivity.
