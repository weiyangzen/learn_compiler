# Research: sources/sysprof/src/sysprof/sysprof-chart-layer-factory-private.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer-factory-private.h`
Private hook declaring `_sysprof_chart_layer_factory_setup()`, which applies a template to a `SysprofChartLayerItem`. It couples the public factory type to internal chart item plumbing. Study note: this is intentionally private because callers are expected to use `SysprofChart`, not manually extend item templates.
