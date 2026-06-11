# Research: sources/sysprof/src/sysprof/sysprof-session-filters-widget.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-session-filters-widget.c`
Purpose: Widget for displaying and manipulating active session filters.
Important symbols/configuration: Holds `SysprofSession *session`; action `sessionfilters.remove-filter` removes a filter by index from the session’s `GtkMultiFilter`; template callbacks stringify filters, choose icon names, build action targets, and clear all filters.
Dependencies/integration: Integrates with `SysprofMarkFilter`/`SysprofMarkCatalog` and expects `sysprof_session_get_filter()` to return a `GtkMultiFilter`/`GtkEveryFilter`.
Risks/study notes: Removal is index-based, so concurrent filter mutations could invalidate positions; generic non-mark filters render as `G_OBJECT_TYPE_NAME(filter)`.
