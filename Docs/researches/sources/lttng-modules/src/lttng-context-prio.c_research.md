# Research: sources/lttng-modules/src/lttng-context-prio.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-prio.c`
- Purpose: records scheduler priority normalized as `p->prio - MAX_RT_PRIO`.
- Important symbols: local wrapper `wrapper_task_prio()`, `prio_record`, `prio_get_value`.
- Dependencies/integration: small compatibility shim instead of using a kernel helper directly.
- Risks/study notes: comment anchors the assumption to kernel v3.0+ behavior; this is not the same value as nice.
