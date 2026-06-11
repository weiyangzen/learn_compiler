# Research: sources/sysprof/src/libsysprof/sysprof-document-counter-private.h

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-counter-private.h`
Internal layout and constructors for `SysprofDocumentCounter`. Important state is the shared interned strings, `GArray` of `SysprofDocumentTimedValue`, min/max cache, id/type, and `begin_time` used by per-value offset calculations.
