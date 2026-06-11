# Research: sources/sysprof/src/libsysprof/sysprof-no-symbolizer.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-no-symbolizer.c`
Purpose: null-object symbolizer implementation. Important symbols/config: overrides only `symbolize()` to return `NULL`; `sysprof_no_symbolizer_get()` returns a process-wide singleton initialized with `g_once_init_enter/leave`. Dependencies: symbolizer base classes. Integration: useful as an explicit “disable symbolization” backend or fallback placeholder. Risk/study note: singleton is intentionally never unreffed.
