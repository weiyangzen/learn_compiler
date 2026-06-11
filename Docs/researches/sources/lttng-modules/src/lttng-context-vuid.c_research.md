# Research: sources/lttng-modules/src/lttng-context-vuid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vuid.c`
- Purpose: exports real user ID translated in the current user namespace.
- Important symbols: `vuid_record`, `vuid_get_value`.
- Dependencies/integration: namespaced counterpart to `uid`.
- Risks/study notes: straightforward credential translation; useful when traces are interpreted within container namespaces.
