# Research: sources/sysprof/src/preload/sysprof-tracer-collector.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/preload/sysprof-tracer-collector.c`
- Purpose: function-entry/exit tracer for builds compiled with GCC instrumentation hooks, emitting Sysprof trace events on every function enter/exit.
- Important symbols: constructor `collector_init_ctor()` runs `backtrace_init()` and `sysprof_collector_init()` before instrumented code executes; `profile_func_enter()` / `profile_func_exit()` map to `__cyg_profile_func_enter/exit` off Apple.
- Dependencies: GLib, `sysprof-capture.h`, local backtrace helper, and constructor support from `gconstructor.h`.
- Integration role: preload/runtime support for very fine-grained tracing; instead of a dedicated frame type, it records stack-based trace events for later post-processing.
- Risks: instrumentation overhead can be extreme; these hook functions are marked `no_instrument_function` to avoid infinite recursion, so missing that attribute would be fatal.
- Study notes: implementation ignores `func`/`call_site` and just captures current backtrace state with a boolean for enter vs exit.
