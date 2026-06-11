# Research: sources/sysprof/src/sysprof/sysprof-column-layer.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-column-layer.c`
Concrete `SysprofXYLayer` subclass rendering 1-pixel-wide vertical bars from normalized XY data, with hover highlighting and item lookup. Key routines are `snapshot()`, `get_index_at_coord()`, and delegation to the bound `SysprofXYSeries` model for hit-tested items. Dependencies include XY-layer/series APIs, chart-layer accent colors, GTK snapshot math, and Graphene rectangles. Risks: hover-color “set” flag is recorded but not used in rendering decisions, hit-testing scans linearly, and column width is fixed at 1 pixel so dense data can alias heavily.
