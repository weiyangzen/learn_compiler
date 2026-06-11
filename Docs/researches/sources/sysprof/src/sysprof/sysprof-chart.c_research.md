# Research: sources/sysprof/src/sysprof/sysprof-chart.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart.c`
Composite `GtkWidget` managing a stack of `SysprofChartLayer` children plus optional data-driven layer instantiation from a `GListModel`. Core behavior includes pointer tracking, hover overlay routing to the picked child layer, click activation via `activate-layer-item` signal, and list-model synchronization that materializes each model row as a `SysprofChartLayerItemWidget`. Dependencies are GTK controllers, `SysprofChartLayerFactory`, `SysprofChartLayerItem`, `SysprofSession`, and CSS init. Integration role: reusable chart container for sections that display time/value data. Risks: `items_changed_cb()` performs position-sensitive child insertion/removal manually, so off-by-one or model/child divergence would be costly; factory-created layer setup errors are only logged downstream.
