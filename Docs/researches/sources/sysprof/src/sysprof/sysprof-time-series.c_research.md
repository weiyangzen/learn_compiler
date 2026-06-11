# Research: sources/sysprof/src/sysprof/sysprof-time-series.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-series.c`
Purpose: Concrete `SysprofSeries` subclass that turns source items into `SysprofTimeSeriesItem` objects using GTK expressions.
Important symbols/configuration: Properties `begin-time-expression`, `end-time-expression`, `label-expression`; series item type is `SYSPROF_TYPE_TIME_SERIES_ITEM`; constructor takes ownership of model/expressions and clears caller refs after `g_object_new`.
Dependencies/integration: Feeds chart layers such as `SysprofTimeSpanLayer`; label expression is used later for in-chart labeling.
Risks/study notes: Changing expressions only updates stored refs/notifications; there is no visible cache invalidation or synthetic `items-changed`, so downstream normalized/derived views must react through property bindings rather than model change events.
