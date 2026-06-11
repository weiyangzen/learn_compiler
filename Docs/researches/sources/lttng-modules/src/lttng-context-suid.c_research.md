# Research: sources/lttng-modules/src/lttng-context-suid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-suid.c`
- Purpose: exports saved set-user-ID in the initial user namespace.
- Important symbols: `suid_record`, `suid_get_value`, `current_suid()`.
- Dependencies/integration: same pattern as `uid/euid`.
- Risks/study notes: direct credential snapshot; namespaced variant is `vsuid`.
