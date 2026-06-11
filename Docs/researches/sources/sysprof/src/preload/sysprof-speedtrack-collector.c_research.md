# Research: sources/sysprof/src/preload/sysprof-speedtrack-collector.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/preload/sysprof-speedtrack-collector.c`
- Purpose: `LD_PRELOAD`-style interceptor that wraps selected libc/GLib calls (`open`, `close`, `fsync`, `fdatasync`, `msync`, `read`, `write`, `sync`, `syncfs`, `g_main_context_iteration`) and emits Sysprof marks/samples tagged as `"speedtrack"`.
- Important symbols: `is_capturing()` limits collection to the main thread (`tid == pid`) and avoids recursion via thread-local `rec_guard`; `hook_func()` lazily resolves real symbols with `dlsym(RTLD_NEXT, ...)` and initializes backtrace capture once.
- Dependencies: glib (`GMainContext`, `GRecMutex`, formatting helpers), libc/syscall APIs, `sysprof-capture.h`, and local `backtrace-helper.h`.
- Integration role: used by spawned profiled processes through preload injection; records wall-clock duration and a backtrace around I/O / main-loop operations so the capture can correlate stalls with code paths.
- Risks: `open()` always consumes a vararg `mode`, even when flags do not require one; hooks rely on symbol interposition semantics and `RTLD_NEXT`; capture is main-thread-only; marking `read`/`write` on hot paths may add overhead.
- Study notes: each wrapper follows the same template: set `rec_guard`, timestamp, call real function, `sysprof_collector_sample()`, then `sysprof_collector_mark()` with a formatted detail string.
