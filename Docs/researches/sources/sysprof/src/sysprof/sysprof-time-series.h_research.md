# Research: sources/sysprof/src/sysprof/sysprof-time-series.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-series.h`
Purpose: Public API for creating and configuring time-series wrappers.
Important symbols/configuration: Constructor plus expression accessors and `sysprof_time_series_dup_label(position)`.
Dependencies/integration: Central adapter for timeline/chart code built on arbitrary source models.
Risks/study notes: The API assumes positions in the wrapper correspond directly to positions in the underlying source model.
