# Research: sources/sysprof/src/sysprof/sysprof-session.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-session.c`
Purpose: Central state object for a profiling session, holding document, time selection/visibility, filters, axes, and analysis toggles.
Important symbols/configuration: Fields include `GtkEveryFilter *filter`, `visible_time_axis`, `selected_time_axis`, three `SysprofTimeSpan`s, and multiple boolean analysis flags; `sysprof_session_set_document()` initializes all time spans from the document span; `select_time()` clamps and may expand visible range; `zoom_to_selection()` syncs visible to selected; `filter_by_mark()` clears all existing filters then appends a single `SysprofMarkFilter`.
Dependencies/integration: Connects document data, filtering, time navigation, value axes, and descriptive formatting for several `SysprofDocument*` item types.
Risks/study notes: Many flags are simple stored booleans with no side effects in this file; filter API assumes multi-filter semantics; `ignore-process-0` defaults differ on `__aarch64__`; `_sysprof_session_describe()` only handles marks, counter values, logs, and processes.
