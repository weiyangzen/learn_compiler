# Research: sources/lttng-modules/src/lttng-context-procname.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-procname.c`
- Purpose: records `current->comm` as a fixed-size text array.
- Important symbols: `procname_record`, `procname_get_value`, field type `array_text(sizeof(current->comm))`.
- Dependencies/integration: no locking; direct read from task struct.
- Risks/study notes: explicitly accepts racy reads against procname writes to avoid mutex/IRQ issues; consumers should treat it as best-effort.
