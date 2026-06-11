# Research: sources/sysprof/src/sysprof/sysprof-chart.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart.h`
Public API for the chart container, its session/title/model properties, layer management, and `activate_layer_item` virtual signal. Dependencies are GTK, `SysprofSession`, and chart-layer types. Study note: `sysprof_chart_new()` is declared here but not implemented in the shown chunk, so consumers likely construct through templates or another compilation unit.
