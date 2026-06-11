# Research: sources/sysprof/src/libsysprof/sysprof-diagnostic.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-diagnostic.c`
Implements `SysprofDiagnostic` as a final `GObject` with read-only `domain`, `message`, and `fatal` properties plus simple getters. Ownership is subtle: `_sysprof_diagnostic_new()` stores incoming pointers directly, and `domain` is typed as `GRefString *` but finalized with `g_free`, so the expected allocation discipline must match this implementation exactly.
