# Research: sources/sysprof/src/sysprof/sysprof-chart-layer.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-chart-layer.h`
Public derivable API for chart layers. The class vfuncs `lookup_item` and `snapshot_motion` define hit-testing and hover overlay behavior used by `SysprofChart`. Study note: all higher-level chart interactivity hinges on subclasses implementing these two hooks coherently.
