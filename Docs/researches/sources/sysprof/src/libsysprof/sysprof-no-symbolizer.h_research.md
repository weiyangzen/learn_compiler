# Research: sources/sysprof/src/libsysprof/sysprof-no-symbolizer.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-no-symbolizer.h`
Purpose: public declaration for the no-op symbolizer. Important symbols: type macros and `sysprof_no_symbolizer_get()`. Dependencies: `sysprof-symbolizer.h`. Integration: callers can pass a symbolizer object even when they want guaranteed misses. Study note: API returns a borrowed singleton, matching the implementation comment.
