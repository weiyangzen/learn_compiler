# Research: sources/sysprof/src/sysprof/sysprof-chart-layer.c

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer.c`
Abstract base class for interactive chart overlays. Key responsibilities are `title` property storage, derived `chart` property via ancestor lookup, tooltip generation by resolving hovered items through `SysprofSession`, and CSS-derived accent color caching. Dependencies include `SysprofChart`, `SysprofWindow`, `SysprofSession`, and GTK widget lifecycle hooks. Integration role: common base for concrete layers such as columns/lines and wrapper layers. Risks: tooltip generation knowingly violates layering by reaching up to the window/session, and accent colors are process-global statics updated by whichever layer sees CSS changes.
