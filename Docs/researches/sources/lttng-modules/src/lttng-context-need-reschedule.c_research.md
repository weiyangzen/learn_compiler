# Research: sources/lttng-modules/src/lttng-context-need-reschedule.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-need-reschedule.c`
- Purpose: records the task’s reschedule-needed flag.
- Important symbols: `need_reschedule_record`, `need_reschedule_get_value`, `test_tsk_need_resched(current)`.
- Dependencies/integration: standard `uint8_t` context.
- Risks/study notes: file contains a harmless double semicolon in `get_value`; semantics are point-in-time and scheduler-racy by nature.
