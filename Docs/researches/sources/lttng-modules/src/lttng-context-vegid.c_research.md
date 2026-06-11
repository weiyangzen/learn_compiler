# Research: sources/lttng-modules/src/lttng-context-vegid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-vegid.c`
- Purpose: exports effective group ID translated in the current user namespace.
- Important symbols: `vegid_record`, `vegid_get_value`, `from_kgid_munged(current_user_ns(), current_egid())`.
- Dependencies/integration: namespaced counterpart to `egid`.
- Risks/study notes: output changes with namespace context, so it is not globally stable across containers.
