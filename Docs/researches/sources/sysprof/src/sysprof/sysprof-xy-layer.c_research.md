# Research: sources/sysprof/src/sysprof/sysprof-xy-layer.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-layer.c`
- Purpose: chart layer that projects an `SysprofXYSeries` through X/Y axes into normalized numeric arrays for drawing.
- Important symbols/configuration: properties `series`, `x-axis`, `y-axis`, `normalized-x`, `normalized-y`, `flip-y`; binding group mirrors series expressions into `normal_x`/`normal_y`; `_sysprof_xy_layer_get_xy()` returns normalized arrays only when both axes are non-pathological.
- Dependencies/integration: depends on `SysprofNormalizedSeries` update notifications to queue redraws; relies on axis private helper `_sysprof_axis_is_pathological()`.
- Risks/study notes: header declares `sysprof_xy_layer_new()` but this file does not implement it; axis/series changes are reflected through binding and normalized-series objects rather than bespoke recomputation code.
