# Research: sources/llvm-project/offload/include/Shared/Profile.h

## Purpose
This header wraps LLVM time profiler support for libomptarget profiling and provides scope macros with source-location details.

## Important APIs and Data Structures
It defines singleton `Profiler`, `beginSection`, `endSection`, and macros `TIMESCOPE`, `TIMESCOPE_WITH_IDENT`, `TIMESCOPE_WITH_NAME_AND_IDENT`, `TIMESCOPE_WITH_RTM_AND_IDENT`, `TIMESCOPE_WITH_DETAILS_AND_IDENT`, and `TIMESCOPE_WITH_DETAILS`.

## Control Flow
`Profiler` initializes LLVM time tracing only when `LIBOMPTARGET_PROFILE` is present, using `LIBOMPTARGET_PROFILE_GRANULARITY` as microsecond granularity. On destruction, it writes the trace to the requested file and cleans up the profiler.

## Dependencies
It depends on `Shared/Debug.h`, `Shared/EnvironmentVar.h`, `SourceInfo` in macro users, LLVM `TimeProfiler`, `Error`, and string utilities.

## Integration Points
Runtime code can add profiling scopes around target regions and data operations. Source-aware macros tie profiler entries back to OpenMP `ident_t` or mapping source metadata.

## Risks
Profiling lifetime is singleton-based; shutdown order affects trace writing. If writing the trace fails, the error is reported through `REPORT()`. The environment variable names are still libomptarget-specific despite a TODO for aliases.

## Test and Build Signals
Setting `LIBOMPTARGET_PROFILE` should produce a time trace file. Tests can validate that profiling-disabled builds/runs do not initialize tracing.
