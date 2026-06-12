# Research: sources/llvm-project/openmp/runtime/src/kmp_stats.h

## Purpose

`kmp_stats.h` declares the optional OpenMP runtime statistics instrumentation layer. When `KMP_STATS_ENABLED` is true, it exposes timer/counter enumerations, per-thread statistic storage, event logging structures, output controls, and instrumentation macros. When statistics are disabled, the same macro surface collapses to no-ops so runtime call sites can remain compiled in source without paying runtime cost.

## Important APIs and Data Structures

- `stats_flags_e` marks timers and counters as `noTotal`, `onlyInMaster`, `noUnits`, `notInMaster`, or `logEvent`.
- `stats_state_e` names coarse thread states such as idle, serial region, barriers, taskwait, explicit task, and teams region.
- `KMP_FOREACH_COUNTER`, `KMP_FOREACH_TIMER`, `KMP_FOREACH_DEVELOPER_TIMER`, and `KMP_FOREACH_EXPLICIT_TIMER` are the central declaration lists. They generate enums, names, flags, arrays, and reporting behavior.
- `timer_e`, `explicit_timer_e`, and `counter_e` are macro-generated enum spaces with sentinel values.
- `logHistogram` stores zero counts plus logarithmic bins of counts and totals.
- `statistic` stores min, max, mean, variance accumulator `m2`, sample count, optional offset, and optional histogram.
- `timeStat` extends `statistic` with static timer metadata lookup helpers.
- `explicitTimer`, `partitionedTimers`, `blockPartitionedTimer`, and `blockThreadState` provide scoped and explicit timing/state helpers.
- `counter` stores a per-thread count plus static counter metadata.
- `kmp_stats_event` and `kmp_stats_event_vector` store start/stop/nesting/timer timeline records.
- `kmp_stats_list` is the per-thread statistics node and list container.
- `kmp_stats_output_module` owns environment-derived output settings and report/timeline printing.
- Public macros include `KMP_COUNT_VALUE`, `KMP_COUNT_BLOCK`, `KMP_OUTPUT_STATS`, `KMP_RESET_STATS`, partitioned timer macros, and thread-state macros.

## Control Flow

Instrumentation sites generally use macros. A counter macro reaches the current thread's `kmp_stats_list` through `__kmp_stats_thread_ptr` and increments a generated counter slot. A value macro adds a sample to the generated timer slot. Partitioned timer macros initialize, push, pop, or exchange timers in a per-thread stack, allowing the runtime to partition thread lifetime into non-overlapping states. State macros update the `stats_state_e` stored in the current thread stats node, with `blockThreadState` restoring the previous state on scope exit.

At startup, external functions declared here initialize globals such as `__kmp_stats_list`, `__kmp_stats_lock`, and `__kmp_stats_start_time`. During execution, each thread owns or receives a `kmp_stats_list` node containing arrays of all timers/counters, one worker-life explicit timer, partitioned timers, nesting state, and an event vector. Output runs through `__kmp_output_stats` or the atexit path and is mediated by `kmp_stats_output_module`.

When `KMP_STATS_ENABLED` is false, all public instrumentation macros are defined as `((void)0)` and none of the statistics classes or globals are exposed by this header.

## Dependencies

The enabled path includes `kmp_config.h`, `kmp_debug.h`, `kmp_stats_timing.h`, C++ standard headers for limits, math, placement new, fixed-width integers, strings, and vectors. It depends on runtime allocation functions (`__kmp_allocate`, `__kmp_free`), lock type `kmp_tas_lock_t`, `KMP_THREAD_LOCAL`, cache alignment macros, and the `tsc_tick_count` clock wrapper. The disabled path deliberately has minimal dependency impact beyond the initial runtime configuration/debug includes.

## Integration Points

Runtime implementation files integrate by placing the instrumentation macros around OpenMP constructs, barriers, tasking, scheduling, and worker lifecycle code. The macro-generated timer and counter names are an internal schema for output tables and event timelines, so adding or renaming entries changes observable report columns. The C-linkage functions integrate with runtime initialization/finalization and allow C files to trigger output/reset. Environment variables described in `kmp_stats_output_module` are the user-facing control surface for stats files, thread output, event output, and plot output.

## Risks

- The macro-generated lists are order-sensitive: enum values, metadata arrays, output tables, and explicit timer mappings must remain synchronized.
- `KMP_FOREACH_EXPLICIT_TIMER` warns that each explicit timer must also appear in `KMP_FOREACH_TIMER`; violating that contract can corrupt timer indexing.
- The header exposes many inline methods that dereference `__kmp_stats_thread_ptr`; instrumentation before thread stats initialization would crash.
- `kmp_stats_event_vector` uses manual allocation and requires explicit `deallocate`, so ownership changes are risky.
- The disabled macro path must stay source-compatible with enabled instrumentation call sites; missing no-op definitions can break non-stats builds.
- `KMP_DEVELOPER_STATS` and `KMP_STATS_HIST` are compile-time switches, so code paths may receive less routine build coverage.

## Test and Build Signals

Build signals should include stats-enabled and stats-disabled configurations, plus developer-stat and histogram configurations when possible. Runtime signals should check every macro category: value timers, block counters, partitioned timer nesting, thread-state scope restoration, reset, per-thread output, aggregate output, and event output. Header changes should also be compiled in C and C++ translation units that include the C-linkage declarations. This research pass inspected the listed source file only; no build or test command was run.
