# Research: sources/sysprof/src/sysprof/sysprof-mark-chart-item.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-chart-item.c`
Purpose: adapt one marks-section catalog item into a time-filtered, sampled `SysprofTimeSeries` suitable for chart display. Important symbols: `constructed()` extracts the underlying `SysprofMarkCatalog`, feeds it into `SysprofTimeFilterModel`, and binds session `"selected-time"` to filter `"time-span"`; `init()` builds pipeline `catalog -> filtered -> sampled -> time_series` using mark `time`, `end-time`, and `message` expressions. Dependencies: session selection state, `SysprofSampledModel`, `SysprofTimeFilterModel`, `SysprofTimeSeries`, marks model item wrapper. Integration role: per-row backing model for `SysprofMarkChartRow`. Risks/study notes: `PROP_MAX_ITEMS` mutates sampled-model limits immediately; getters mostly return raw retained pointers without extra validation.
