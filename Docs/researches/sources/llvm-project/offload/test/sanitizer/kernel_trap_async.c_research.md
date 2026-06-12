# Research: sources/llvm-project/offload/test/sanitizer/kernel_trap_async.c

## Purpose
Lit regression test for asynchronous OpenMP target regions that end in a device-side `__builtin_trap()`. It verifies that libomptarget reports the trapped kernel, preserves useful launch traces, and can symbolize the trapping source when debug info is enabled.

## Important APIs/data structures
Uses `#pragma omp target nowait`, `#pragma omp taskwait`, and `__builtin_trap()`; the lit harness toggles `OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES` and symbolization state.

## Control flow
`main` launches two empty asynchronous target regions, launches a third asynchronous target region that traps, then reaches `taskwait` so the runtime observes the asynchronous failure.

## Dependencies
Depends on OpenMP offload compilation/run substitutions, libomptarget GPU plugins, GPU memory-fault/trap reporting, FileCheck, and backend `UNSUPPORTED` feature gates in the file.

## Integration points
Integrated into the offload lit sanitizer suite as a negative test for runtime diagnostics; it protects libomptarget error reporting rather than normal computation.

## Risks
The failure is intentionally crash-like and backend-sensitive; unsupported GPU/host triples document devices where trap reporting is unavailable or unstable. Line-number checks depend on the relative position of the target region.

## Test/build signals
RUN lines compile optimized and debug variants, expect `%not --crash`, and FileCheck both generic trap diagnostics and optional `TRACE`/`DEBUG` launch-location output.

## Source notes
This report covers only `sources/llvm-project/offload/test/sanitizer/kernel_trap_async.c` (40 source lines) from work item `group_006395`.
