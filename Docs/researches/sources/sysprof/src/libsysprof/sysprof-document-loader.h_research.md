# Research: sources/sysprof/src/libsysprof/sysprof-document-loader.h

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-loader.h`
Public loader API covering constructors, symbolizer injection, progress/message access, async/sync load, and task listing. `dup_message()` is the preferred string-returning status API; `get_message()` is retained only as a deprecated compatibility entry.
