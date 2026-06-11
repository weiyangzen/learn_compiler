# Research: sources/sysprof/src/sysprof/sysprof-time-series-item.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-series-item.h`
Purpose: Public read-only API for the wrapped time-series item.
Important symbols/configuration: Accessors for `begin_time`, `end_time`, `duration`, and raw `item`.
Dependencies/integration: Consumers receive these from `SysprofTimeSeries` via `GListModel`.
Risks/study notes: Underlying item type remains opaque `gpointer`.
