# Research: sources/sysprof/src/sysprof/sysprof-mark-filter.h

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-mark-filter.h`
Public API for constructing a mark-overlap `GtkFilter` from a document and catalog. Only exposes `new()` and `get_catalog()`. Study note: header includes `sysprof-session.h` for document/catalog types rather than narrower forward declarations.
