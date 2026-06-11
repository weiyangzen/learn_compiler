# Research: sources/sysprof/src/sysprof/sysprof-time-series-item.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-series-item.c`
Purpose: Immutable wrapper exposing begin time, end time, duration, and raw item for a time-series entry.
Important symbols/configuration: Stores `begin_time_expression`, `end_time_expression`, and `item`; getters evaluate expressions on demand into `GValue` and compute duration as `end - begin`.
Dependencies/integration: Output item type for `SysprofTimeSeries`.
Risks/study notes: `_new()` assigns `item` and expressions directly without taking additional refs, so callers must pass owned references consistently; repeated getter calls re-evaluate expressions each time.
