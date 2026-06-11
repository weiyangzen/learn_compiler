# Research: sources/sysprof/src/sysprof/sysprof-category-icon.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-category-icon.c`
Tiny final `GtkWidget` that renders a solid rectangle filled from a static category-to-color table keyed by `SysprofCallgraphCategory`. Important pieces are `category_colors[]`, `snapshot()`, property `category`, and helper `sysprof_callgraph_category_get_color()`. It depends on the callgraph category enum from Sysprof and GTK snapshot rendering. Risk: setter rejects category `<= 0`, so “uncategorized” cannot be set through API even though it is the default property value and initial state.
