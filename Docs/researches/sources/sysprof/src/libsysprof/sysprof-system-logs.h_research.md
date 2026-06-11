# Research: sources/sysprof/src/libsysprof/sysprof-system-logs.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-system-logs.h`
- Public opaque instrument type for system-log collection with only `new()` and type declarations.
- Study note: feature availability is effectively runtime/build-time gated by the `.c` file’s `HAVE_LIBSYSTEMD` handling, not by API shape.
