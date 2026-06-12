# Research: sources/rust/src/tools/rust-analyzer/crates/profile/src/stop_watch.rs

## Purpose
This file implements a stopwatch that measures elapsed wall time, memory delta, and optionally retired instruction counts for profiling rust-analyzer operations.

## Important APIs and Data Structures
- `StopWatch` stores start `Instant`, starting `MemoryUsage`, and optionally a Linux `perf_event::Counter`.
- `StopWatchSpan` stores elapsed `Duration`, optional instruction count, and memory delta.
- `StopWatch::start()` initializes all counters.
- `StopWatch::elapsed()` returns a snapshot span since start.
- `Display for StopWatchSpan` formats time, scaled instructions, and memory.

## Control Flow
On supported Linux architectures, `start` checks a cached `RA_DISABLE_PERF` decision, tries to build and enable a perf counter, and logs failures to stderr instead of failing. All platforms capture starting memory and time. `elapsed` computes wall time, reads the instruction counter if present, computes `MemoryUsage::now() - start_memory`, and packages the result.

## Dependencies
The file depends on `MemoryUsage` from the same crate, standard `Instant` and `Duration`, and target-specific `perf-event` when enabled by cfg. It uses stderr logging for perf setup/read failures.

## Integration Points
`StopWatch` is re-exported from `profile/src/lib.rs` for callers that need lightweight scoped measurements. It composes with `memory_usage.rs` and the manifest's target-specific `perf-event` dependency.

## Risks
Perf syscalls can fail because of kernel permissions, unsupported environments, or tools like rr; the `RA_DISABLE_PERF` escape hatch avoids those syscalls after first check. Memory deltas inherit platform limitations from `MemoryUsage`. `elapsed` requires `&mut self` because reading the counter is mutable.

## Test and Build Signals
There are no local tests. Build signals include target-specific compilation with and without `perf-event`. Runtime signals include successful formatting and graceful stderr-only degradation when perf counters cannot be created or read.
