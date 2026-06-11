# Research: sources/sysprof/src/sysprof/sysprof-xy-layer-private.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-xy-layer-private.h`
- Purpose: private layout/state definition for XY chart layers.
- Important symbols/configuration: `SysprofXYLayer` stores `series_bindings`, `SysprofXYSeries`, `x_axis`, `y_axis`, normalized X/Y series, and `flip_y`; private helper `_sysprof_xy_layer_get_xy()`.
- Dependencies/integration: bridges `SysprofChartLayer`, `SysprofAxis`, `SysprofXYSeries`, and `SysprofNormalizedSeries`.
- Risks/study notes: this is internal structure ABI; consumers must not depend on layout outside the module.
