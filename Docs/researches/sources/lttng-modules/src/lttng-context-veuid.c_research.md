# Research: sources/lttng-modules/src/lttng-context-veuid.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-veuid.c`
- Purpose: exports effective user ID translated in the current user namespace.
- Important symbols: `veuid_record`, `veuid_get_value`.
- Dependencies/integration: uses `current_user_ns()` instead of `init_user_ns`.
- Risks/study notes: namespaced counterpart to `euid`.
