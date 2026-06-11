# Research: sources/sysprof/src/sysprof/sysprof-line-layer.h

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-line-layer.h`
Public API for `SysprofLineLayer`, exposing constructor and style toggles. It subclasses `SysprofXYLayer`, so flip-Y comes from the parent despite declarations here for `get/set_flip_y`. Study note: header advertises flip-Y methods but this file does not implement them, implying inheritance-based availability rather than local implementation.
