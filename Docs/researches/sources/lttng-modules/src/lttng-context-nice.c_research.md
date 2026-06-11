# Research: sources/lttng-modules/src/lttng-context-nice.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-nice.c`
- Purpose: records `task_nice(current)`.
- Important symbols: `nice_record`, `nice_get_value`.
- Dependencies/integration: integer context field appended into channel/event/static contexts.
- Risks/study notes: straightforward, but note it records Linux nice value rather than scheduler priority.
