# Research: sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/sysprof-live-unwinder.c`
- Purpose: `GObject` that tracks live processes and emits capture records for process/map/sample events, optionally replacing user frames with live-unwound ones.
- Important symbols:
  - `live_pids_by_pid` hash table caches `SysprofLiveProcess` objects.
  - `sysprof_live_unwinder_find_pid()` lazily creates process state, captures `/proc/<pid>/mountinfo`, parses `/proc/<pid>/maps`, and writes initial map/process records into the capture.
  - `sysprof_live_unwinder_process_sampled_with_stack()` preserves non-user contexts, synthesizes `PERF_CONTEXT_USER` if needed, requests unwind, and only adopts the DWARF result if it is longer than the original chain.
- Dependencies: GLib/GObject, sysprof capture writer, local maps parser and live-process module.
- Integration role: high-level bridge from perf events to Sysprof capture semantics.
- Risks:
  - `closed` signal is declared but not emitted in visible code.
  - process discovery eagerly scans `/proc` at construction time, which can be expensive.
  - capture insertion of `/proc` files is best-effort and silently skips failures.
- Study notes: the design preserves raw callchains unless live unwinding demonstrably improves them.
