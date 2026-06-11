# Research: sources/sysprof/src/sysprof/sysprof-color-iter-private.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-color-iter-private.h`
Private iterator struct and API for cycling through a fixed palette of `GdkRGBA` colors. Integration role is lightweight shared color assignment for charts/graphs. Study note: header exposes stack-allocated iterator state, avoiding allocations in callers.
