# Research: sources/sysprof/src/sysprof/sysprof-time-label.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-label.c`
Purpose: GTK widget that formats either a duration or an absolute time offset into a compact label.
Important symbols/configuration: Modes `MODE_TIME_OFFSET` and `MODE_DURATION`; property trio `duration`, `time-offset`, `show-zero`; `set_internal()` chooses unit formatting from microseconds to seconds and updates both duration/time-offset notifies.
Dependencies/integration: Uses `SYSPROF_NSEC_PER_SEC` and plain GTK label composition.
Risks/study notes: One widget stores only one active mode, so the inactive getter returns `0`; formatting strings use narrow non-breaking spaces in some branches and plain spaces in others.
