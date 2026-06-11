# Research: sources/sysprof/src/sysprof/sysprof-chart-layer-item.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item.c`
Simple object pairing an arbitrary source `item` with a mutable `SysprofChartLayer`. Important symbols are construct-only `item`, notify-on-change `layer`, and the minimal ownership model in `dispose()`. Dependencies are just GObject and `SysprofChartLayer`. Integration role: the factory/template system binds per-row data to a chart layer instance. Risk: `get_item()` returns `gpointer`, so type safety is entirely conventional.
