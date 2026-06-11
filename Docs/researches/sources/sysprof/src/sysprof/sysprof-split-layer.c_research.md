# Research: sources/sysprof/src/sysprof/sysprof-split-layer.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-split-layer.c`
Purpose: Chart-layer container that vertically splits available space between top and bottom child layers.
Important symbols/configuration: Holds `top` and `bottom` `GtkWidget*`; custom `measure()` takes max child size and doubles vertical requirement; `size_allocate()` gives each half the height with `floor/ceil` split.
Dependencies/integration: Subclass of `SysprofChartLayer`; composes two other chart layers.
Risks/study notes: No custom draw/snapshot, so visual output depends entirely on children; uneven heights are possible by floor/ceil rounding.
