# Research: sources/lttng-modules/src/lttng-context-migratable.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-migratable.c`
- Purpose: reports whether the current task is migratable (`!current->migrate_disable`).
- Important symbols: `migratable_record`, `migratable_get_value`.
- Dependencies/integration: emits `uint8_t`; registered through the common context append path.
- Risks/study notes: this is a snapshot of task state, not a scheduler guarantee for the whole event processing window.
