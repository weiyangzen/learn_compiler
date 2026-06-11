# Research: sources/sysprof/src/sysprof/sysprof-expression-map-model.h

Source group: `group-007639-4163278b1f5e`
Grouped report: `Docs/researches/groups/group-007639-4163278b1f5e_research.md`

## `sources/sysprof/src/sysprof/sysprof-expression-map-model.h`
Public constructor and property API for the expression-mapping model. It exposes the adapter as an object type while the list/section interfaces are implicit. Study note: callers need to know it is also a `GListModel`; that contract is not stated in function names but is established by the implementation.
