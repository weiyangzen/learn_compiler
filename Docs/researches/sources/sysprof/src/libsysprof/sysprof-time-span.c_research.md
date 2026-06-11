# Research: sources/sysprof/src/libsysprof/sysprof-time-span.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-time-span.c`
- Registers `SysprofTimeSpan` as a boxed type and implements shallow copy/free.
- Important symbols: `G_DEFINE_BOXED_TYPE`, `sysprof_time_span_copy()`, `sysprof_time_span_free()`.
- Study note: the type is POD-like, so copy is simple `g_memdup2()` with no deep ownership.
