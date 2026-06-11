# Research: sources/sysprof/src/sysprof/sysprof-time-series-item-private.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-series-item-private.h`
Purpose: Private constructor declaration for `SysprofTimeSeriesItem`.
Important symbols/configuration: `_sysprof_time_series_item_new(item, x_expression, y_expression)`.
Dependencies/integration: Used by `SysprofTimeSeries` to wrap source items with begin/end expressions.
Risks/study notes: Ownership expectations are implicit; caller passes already-ref’d expressions.
