# Research: sources/sysprof/src/libsysprof-capture/tests/find-temp-allocs.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/find-temp-allocs.c`
- Purpose: utility that estimates temporary allocations by looking for immediate alloc/free address reuse after sorting events.
- Important symbols/configuration: global `allocinfo`, `Alloc` record, `compare_alloc()`, `find_temp_allocs()` summary output for total/temp/leaked allocations.
- Dependencies/integration: GLib dynamic arrays and the public capture reader.
- Risks/study notes: the heuristic is intentionally simple: it sorts by `(pid, tid, time, addr)` and treats a free of the previous address as temporary, so results are approximate rather than authoritative. Cross-thread/time reordering is partly addressed by sorting, but allocator address reuse can still distort counts.
