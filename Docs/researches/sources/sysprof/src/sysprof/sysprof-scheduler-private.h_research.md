# Research: sources/sysprof/src/sysprof/sysprof-scheduler-private.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-scheduler-private.h`
Purpose: Private scheduling API for incremental background work on the main loop.
Important symbols/configuration: `SysprofSchedulerCallback(deadline, user_data)` returns `gboolean` to indicate rescheduling; `add`, `add_full`, `remove`, and inline `sysprof_scheduler_clear()`.
Dependencies/integration: Internal-only header on top of `glib-object`.
Risks/study notes: Handler IDs are opaque `gsize`; `clear()` zeroes the caller slot before removal to avoid double-remove patterns.
