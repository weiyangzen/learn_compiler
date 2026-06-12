# Research: sources/rust/src/tools/rust-analyzer/crates/profile/src/lib.rs

## Purpose
This is the public entry point for the `profile` crate. It re-exports memory and stopwatch helpers and provides an RAII `CpuSpan` wrapper around optional gperftools CPU profiling.

## Important APIs and Data Structures
- Re-exports `Bytes`, `MemoryUsage`, `StopWatch`, and `StopWatchSpan`.
- `CpuSpan` is a zero-field public guard type whose `Drop` stops profiling when enabled.
- `cpu_span()` starts CPU profiling if compiled with `cpu_profiler`, otherwise emits a diagnostic to stderr and still returns a guard.
- `memory_usage()` returns `MemoryUsage::now()`.
- `IN_SCOPE` is a thread-local `RefCell<bool>` currently defined but unused in this file.

## Control Flow
Calling `cpu_span()` conditionally starts `google_cpu_profiler` with `./out.profile`; without the feature it prints a message explaining how to enable profiling. Dropping `CpuSpan` stops profiling, reports the raw profile path, attempts to run `pprof -svg <current_exe> out.profile`, and writes `out.svg` if rendering succeeds. `memory_usage()` is a direct forwarding helper.

## Dependencies
The crate depends on internal modules `memory_usage`, `stop_watch`, and conditionally `google_cpu_profiler`. Runtime CPU rendering depends on the external `pprof` binary and the current executable path.

## Integration Points
Downstream rust-analyzer code can create a `CpuSpan` guard around work to generate a CPU profile. `StopWatch` and `MemoryUsage` are exported as reusable profiling primitives for code paths that need lightweight local measurements.

## Risks
CPU profiling writes fixed file names in the current directory, which can overwrite previous data. The `Drop` implementation uses `unwrap()` on current directory, executable path, and SVG writes after profiling has stopped, so environment issues can panic during guard drop. Without the feature, `cpu_span()` produces stderr noise if called.

## Test and Build Signals
There are no tests in this file. Build signals come from compiling with and without `cpu_profiler`. Runtime CPU profiling should be validated manually with gperftools and optionally `pprof`.
