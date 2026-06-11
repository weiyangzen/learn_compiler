# Research: sources/sysprof/src/sysprof/sysprof-duplex-layer.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-duplex-layer.c`
Composite chart layer that vertically stacks an `upper_layer` and `lower_layer` inside a `GtkBoxLayout`. Important API is the two layer properties and reparenting logic in the setters. Dependencies are only `SysprofChartLayer` and GTK layout APIs. Integration role: combine two interactive layers into a single chart-layer object. Risk: no forwarding of `lookup_item` or hover behavior is implemented here, so interactivity depends entirely on child widgets being directly picked by `SysprofChart`.
