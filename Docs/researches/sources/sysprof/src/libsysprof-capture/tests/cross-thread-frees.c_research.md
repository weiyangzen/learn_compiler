# Research: sources/sysprof/src/libsysprof-capture/tests/cross-thread-frees.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/cross-thread-frees.c`
- Purpose: standalone utility that detects allocations freed by a different thread than the allocating thread.
- Important symbols/configuration: heap-record `Stack`, `stack_new()`, `stack_free()`, `cross_thread_frees()`, keyed by `alloc_addr`.
- Dependencies/integration: GLib hash tables plus allocation frames from the capture reader.
- Risks/study notes: `alloc_addr` is converted with `GINT_TO_POINTER`, which can truncate on platforms where capture addresses exceed pointer-sized signed-int helper assumptions. The tool ignores unmatched frees and does no corruption checking beyond reader failures.
