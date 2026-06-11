# Research: sources/lttng-modules/src/lttng-context-sgid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-sgid.c`
- Purpose: exports saved set-group-ID in the initial user namespace.
- Important symbols: `sgid_record`, `sgid_get_value`, `current_sgid()`.
- Dependencies/integration: same static-context template as gid/egid.
- Risks/study notes: host namespace mapping only; namespaced variant is `vsgid`.
