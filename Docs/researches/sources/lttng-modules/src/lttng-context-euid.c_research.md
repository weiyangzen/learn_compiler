# Research: sources/lttng-modules/src/lttng-context-euid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-euid.c`
- Purpose: exports effective user ID in the initial user namespace.
- Important symbols: `euid_record`, `euid_get_value`, `from_kuid_munged(&init_user_ns, current_euid())`.
- Dependencies/integration: mirrors the egid/uid context pattern.
- Risks/study notes: host-namespace translation is fixed to `init_user_ns`; namespaced variant lives in `veuid`.
