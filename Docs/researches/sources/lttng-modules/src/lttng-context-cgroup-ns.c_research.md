# Research: sources/lttng-modules/src/lttng-context-cgroup-ns.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-cgroup-ns.c`
- Purpose: adds current task cgroup namespace inode number as context when supported.
- Important symbols: `cgroup_ns_get_size`, `cgroup_ns_record`, `cgroup_ns_get_value`, static `ctx_field`, `lttng_add_cgroup_ns_to_ctx()`.
- Dependencies/integration: compiled only with `CONFIG_CGROUPS` and specific kernel-version checks; reads `current->nsproxy->cgroup_ns->ns.inum`.
- Risks/study notes: tolerates `current->nsproxy == NULL` by recording `0`; follows the recurring LTTng context pattern of duplicate-check, append, `wrapper_vmalloc_sync_mappings()`.
