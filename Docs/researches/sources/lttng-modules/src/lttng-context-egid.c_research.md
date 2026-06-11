# Research: sources/lttng-modules/src/lttng-context-egid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-egid.c`
- Purpose: exports effective group ID in the initial user namespace.
- Important symbols: `egid_record`, `egid_get_value`, `from_kgid_munged(&init_user_ns, current_egid())`.
- Dependencies/integration: uses kernel cred helpers plus static context registration.
- Risks/study notes: this is the host-namespace form; compare with `vegid` for current-namespace translation.
