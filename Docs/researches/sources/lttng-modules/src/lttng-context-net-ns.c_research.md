# Research: sources/lttng-modules/src/lttng-context-net-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-net-ns.c`
- Purpose: records network namespace inode number.
- Important symbols: `net_ns_record`, `net_ns_get_value`, `current->nsproxy->net_ns->ns.inum`.
- Dependencies/integration: built only under `CONFIG_NET_NS`.
- Risks/study notes: same namespace-access assumption as peers: current task namespace pointers may be dereferenced directly.
