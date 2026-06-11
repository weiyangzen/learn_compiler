# Research: sources/sysprof/src/sysprof/sysprof-chart-layer-item-widget.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer-item-widget.c`
Adapter widget that wraps a `SysprofChartLayerItem` and re-parents that item’s current `layer` child into itself. Important logic is `notify::layer` handling, forwarding of `lookup_item` and `snapshot_motion` to the current child layer, and defensive `disposed` flagging. Dependencies are `SysprofChartLayer`, `SysprofChartLayerItem`, and GTK parenting APIs. Risk: this relies on reparenting layer widgets live; any external parent ownership assumptions would break.
