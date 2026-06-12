# Research: sources/rust/src/tools/rust-analyzer/crates/profile/src/google_cpu_profiler.rs

## Purpose
This file wraps the gperftools CPU profiler C API so rust-analyzer profiling sessions can start and stop safely from Rust when the `cpu_profiler` feature is enabled.

## Important APIs and Data Structures
- `ProfilerStart` and `ProfilerStop` are imported from the native `profiler` library.
- `start(path: &Path)` converts the output path to `CString`, calls `ProfilerStart`, and records the running state.
- `stop()` calls `ProfilerStop` and resets the running state.
- The atomic state machine uses `OFF`, `ON`, and `PENDING` with `AtomicUsize` and `compare_exchange`.

## Control Flow
`start` transitions `OFF -> PENDING`, converts the requested output path, invokes the C profiler, then transitions `PENDING -> ON`. If the initial transition fails, it panics because a profiler is already active. If the C API returns zero, it panics because profiling could not start. `stop` requires `ON -> PENDING`, invokes the C stop function, and transitions back to `OFF`.

## Dependencies
This file depends on the gperftools native library through `#[link(name = "profiler")]`, standard FFI types, `CString`, `Path`, and atomics. It is compiled only through the parent module when the `cpu_profiler` feature is enabled.

## Integration Points
`profile/src/lib.rs` calls `start("./out.profile")` in `cpu_span()` and calls `stop()` from `CpuSpan::drop`. The state machine protects that public RAII wrapper from nested or mismatched profiler spans.

## Risks
The FFI boundary assumes the native `profiler` library is installed and ABI-compatible. The path is converted through `path.display().to_string()`, so non-UTF-8 paths are lossy but still converted. Panics on invalid state make nested profiling misuse visible but can terminate tests or tools.

## Test and Build Signals
There are no local unit tests. Build validation requires enabling `cpu_profiler` and linking gperftools. Runtime validation requires a profile file to be produced and `ProfilerStart`/`ProfilerStop` state transitions to remain balanced.
