# Research: sources/sysprof/src/sysprof/sysprof-mark-chart.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-chart.c`
Purpose: container widget mapping a `SysprofMarksSectionModel` into a `GtkListView` of `SysprofMarkChartRow`s. Important symbols: `map_func()` turns each model item into a `SysprofMarkChartItem` and binds parent `"max-items"` to child `"max-items"`; `toggle_group_button_clicked_cb()` dispatches `"markssection.toggle-group"` using catalog group names and flips icon/hidden state. Dependencies: marks section model, map-list model, internal CSS/resources, mark chart row/item types. Integration role: top-level chart side of the marks section, coordinating grouped visibility. Risks/study notes: group-button hidden state is tracked via ad hoc object data; correctness depends on group name stability.
