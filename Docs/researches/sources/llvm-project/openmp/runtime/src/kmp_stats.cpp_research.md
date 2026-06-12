# Research: sources/llvm-project/openmp/runtime/src/kmp_stats.cpp

## Purpose

`kmp_stats.cpp` implements the OpenMP runtime statistics subsystem declared in `kmp_stats.h`. It turns per-thread timers, counters, event records, and histograms into aggregate reports, optional per-thread reports, and optional Ploticus timeline inputs. The file owns the concrete behavior for sample accumulation, timer stack transitions, event sorting, statistics list allocation, output-file selection, and exported C lifecycle functions.

## Important APIs and Data Structures

- `statInfo timeStat::timerInfo[]` and `counter::counterInfo[]` are generated from the `KMP_FOREACH_TIMER` and `KMP_FOREACH_COUNTER` macros, preserving names and flags for reporting and filtering.
- `kmp_stats_output_module::timerColorInfo[]` and `globalColorArray[]` assign colors to event-enabled timers.
- `statistic::addSample`, `operator+=`, `scale`, and `format` implement online min/mean/max/standard-deviation aggregation and formatted output.
- `logHistogram::binMax`, `findBin`, `addSample`, and `format` implement base-10 magnitude bins for optional distributions.
- `explicitTimer::{start,stop,pause,resume,reset}` records elapsed tick samples and, for event-enabled timers, emits timeline events with nesting depth.
- `partitionedTimers::{init,push,pop,exchange,windup}` maintains a stack of mutually exclusive timers for a thread.
- `kmp_stats_event_vector` owns a manually allocated growable array of `kmp_stats_event` records and sorts it by start time before printing.
- `kmp_stats_list` is a circular doubly linked list of per-thread statistic nodes, with placement-new allocation through `__kmp_allocate`.
- Exported C functions include `__kmp_stats_init`, `__kmp_stats_fini`, `__kmp_reset_stats`, `__kmp_output_stats`, and `__kmp_accumulate_stats_at_exit`.

## Control Flow

Initialization enters `__kmp_stats_init`, initializes `__kmp_stats_lock`, captures `__kmp_stats_start_time`, constructs `kmp_stats_output_module`, and creates the sentinel `kmp_stats_list`. The output module constructor calls `init`, reads `KMP_STATS_FILE`, `KMP_STATS_EVENTS_FILE`, `KMP_STATS_PLOT_FILE`, `KMP_STATS_THREADS`, and `KMP_STATS_EVENTS`, expands filename escapes such as `%p`, `%e`, and `%t`, and either sets event colors or clears timer event flags.

During runtime, callers add samples to per-thread `timeStat` objects, increment `counter` objects, and manipulate explicit or partitioned timers through macros in the header. `explicitTimer::start` records a tick and increments event nesting when relevant. `stop` ignores zero start times, accumulates elapsed ticks minus paused intervals, emits an event offset from the global start time when enabled, then clears `startTime`.

Report generation starts in `__kmp_output_stats`, which delegates to `kmp_stats_output_module::outputStats` and then resets all statistics. `outputStats` first winds up every thread's partitioned timers and life timer, opens the stats and events files, prints run metadata, optionally prints per-thread timer/counter tables and events, aggregates timers and counters across the list, optionally writes the Ploticus script, then prints aggregate timer and counter tables. `__kmp_accumulate_stats_at_exit` uses `KMP_XCHG_FIXED32` to ensure output is emitted only once. Finalization emits exit stats, deallocates list nodes, and deletes global output/list objects.

## Dependencies

This file directly includes `kmp.h`, `kmp_lock.h`, `kmp_stats.h`, and `kmp_str.h`. It relies on runtime allocation/free helpers, thread-local `__kmp_stats_thread_ptr`, `kmp_safe_raii_file_t`, lock initialization, CPU info, `KMP_XCHG_FIXED32`, `KMP_CHECK_SYSFAIL`, `KA_TRACE`-style diagnostics via included headers, and string boolean matching from `__kmp_str_match_true`. System dependencies include file I/O, environment variables, `getpid`, `gethostname`, `/proc/self/cmdline`, time formatting, `qsort`, and C++ streams.

## Integration Points

The file is the implementation target for all stats macros in `kmp_stats.h`. OpenMP runtime code can instrument hot paths by using those macros without depending on the output machinery directly. Runtime startup and shutdown integrate through the exported C functions. Event timeline output integrates with Ploticus through `events.dat` and `events.plt` formatted files. CPU metadata integration comes through `__kmp_cpuinfo` for x86/x86_64 report headers.

## Risks

- `explicitTimer::stop` pushes events through `__kmp_stats_thread_ptr` for nest-level lookup even when a non-null `stats_ptr` is provided; misuse during shutdown or cross-thread stopping could produce incorrect nesting.
- The event vector copy in `outputStats` is shallow because `kmp_stats_event_vector events = (*it)->getEventVector()` copies the raw pointer. This is acceptable for read-only printing but risky if ownership semantics change.
- Manual allocation, placement new, explicit destructor calls, and no destructor body for event vectors make ownership fragile.
- `getImageName` reads `/proc/self/cmdline`, so filename expansion is platform-sensitive.
- Histogram standard deviation formatting divides by `sampleCount`; callers avoid this for zero samples, but direct `getSD()` use requires care.
- `statsPrinted` prevents duplicate atexit output, but concurrent output/reset calls outside that path would still need external synchronization.

## Test and Build Signals

Useful build signals include compiling with `KMP_STATS_ENABLED` on and off, with event printing enabled, and on non-Linux platforms where `/proc/self/cmdline` behavior may differ. Runtime signals should cover `KMP_STATS_FILE` filename escapes, `KMP_STATS_THREADS`, `KMP_STATS_EVENTS`, reset-after-output behavior, atexit output idempotence, nested partitioned timers, zero-sample timers, histogram builds with `KMP_STATS_HIST`, and event sorting/plot file generation. This research pass inspected the listed source file only; no build or test command was run.
