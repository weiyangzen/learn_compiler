# Research: sources/lttng-modules/src/lttng-context-uid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-uid.c`
- Purpose: exports real user ID in the initial user namespace.
- Important symbols: `uid_record`, `uid_get_value`, `current_uid()`.
- Dependencies/integration: uses `from_kuid_munged(&init_user_ns, ...)`.
- Risks/study notes: host-namespace identity, not caller namespace identity.
