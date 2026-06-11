# Research: sources/sysprof/src/sysprof/sysprof-line-layer.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-line-layer.c`
Purpose: chart layer rendering XY data as a line/spline, optionally dashed/filled, with hover hit-testing. Important symbols: `sysprof_line_layer_snapshot()` draws with Cairo over normalized XY arrays from `_sysprof_xy_layer_get_xy()`; `snapshot_motion()` and `lookup_item()` find nearest points within `NEAR_DISTANCE`; properties are `antialias`, `color`, `dashed`, `fill`, `spline`. Dependencies: `SysprofXYLayer`, `SysprofChartLayer`, Cairo/GDK color helpers, chart accent color fallback. Integration role: reusable visualization primitive for many charts. Risks/study notes: X data is assumed sorted and silently skips regressions; color semantics use a synthetic black fallback to distinguish “unset” vs explicit color; hover search is linear over visible range.
