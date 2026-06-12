# Research: sources/llvm-project/polly/lib/CodeGen/PerfMonitor.cpp

## Purpose
`PerfMonitor.cpp` injects runtime performance counters into generated Polly code, measuring total process cycles, total cycles spent in SCoPs, per-SCoP cycles, and per-SCoP trip counts.

## Important APIs/data structures
The `PerfMonitor` class exposes initialization and region start/end insertion. It creates weak globals such as `__polly_perf_cycles_total_start`, `__polly_perf_initialized`, `__polly_perf_cycles_in_scops`, per-SCoP `_cycles`, and `_trip_count`. It builds `__polly_perf_init`, `__polly_perf_final`, uses `atexit`, `llvm.global_ctors`, x86 `rdtscp`, and `RuntimeDebugBuilder` printing helpers.

## Control flow
`initialize` creates shared globals, per-SCoP counters, inserts the final reporting function once, installs an initializer in global constructors, and appends this SCoP to final reporting. The initializer guards against multiple runs, registers the final reporter with `atexit`, and records the starting cycle count. Region start stores a cycle timestamp; region end computes elapsed cycles, accumulates global and per-SCoP totals, and increments the trip count.

## Dependencies
It depends on LLVM module/global construction, x86 intrinsic declarations, target triple inspection, Polly `Scop` names and entry/exit strings, and runtime printing support.

## Integration points
Polly code generation can instantiate `PerfMonitor` around emitted SCoP regions. The final report is emitted at process exit as text/CSV-like rows.

## Risks
Only `x86_64` is supported; other targets print a not-supported message and skip counters. Static globals `FinalReporting`, `FinalStartBB`, and `ReturnFromFinal` are process-global within the compiler, so multi-module behavior relies on weak linkage and initializer guards. Cycle counts are raw TSC-like values, not wall time, and can be affected by CPU migration or frequency behavior.

## Test/build signals
Tests should check symbol/global creation, constructor list updates preserving existing entries, x86-only intrinsic usage, region start/end insertion, and final report appending for multiple SCoPs. Non-x86 targets should compile without `rdtscp` use in region hooks.
