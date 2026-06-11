# Research: sources/sysprof/src/libsysprof/sysprof-process-info.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-process-info.c`
Purpose: implements atomic-refcounted `SysprofProcessInfo`. Important symbols/config: boxed type registration, constructor that creates layout/cache/bitset and a fallback process symbol `"Process %d"` with textual pid, and finalize that clears nested objects. Dependencies: `sysprof-symbol-private.h` for `_sysprof_symbol_new()`. Integration: canonical per-pid state container that can survive sharing across async symbolization paths. Risks/study notes: constructor stores `mount_namespace` without taking a ref, so caller ownership discipline matters; pid 0 is marked as kernel process in the fallback symbol.
