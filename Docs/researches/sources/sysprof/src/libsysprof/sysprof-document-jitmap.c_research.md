# Research: sources/sysprof/src/libsysprof/sysprof-document-jitmap.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-jitmap.c`
Frame subtype that lazily parses a variable-length JIT symbol table of `address + NUL-terminated name` pairs into an internal `GArray`. There are two obvious implementation issues: property `"size"` is declared as a string though the getter returns a `guint`, and the allocated `jitmaps` array is never released because no finalize/dispose is defined.
