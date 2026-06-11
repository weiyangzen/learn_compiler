# Research: sources/sysprof/src/sysprof/sysprof-chart-layer-private.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer-private.h`
Private accessors for globally cached accent foreground/background colors used by chart layers. Integration role is theme-derived color sharing. Study note: values are populated by `sysprof-chart-layer.c` CSS change handling, so callers depend on at least one layer having resolved CSS.
