# Research: sources/rust/src/tools/rust-analyzer/crates/profile/src/memory_usage.rs

## Purpose
This file provides a memory-usage snapshot abstraction similar to `Instant`, letting callers measure current allocated memory and deltas between snapshots.

## Important APIs and Data Structures
- `MemoryUsage { allocated: Bytes }` stores one allocation measurement.
- `MemoryUsage::now()` selects an implementation based on features and platform.
- `Bytes(isize)` wraps byte counts and provides `new`, `megabytes`, `Display`, `AddAssign<usize>`, and subtraction.
- `memusage_linux()` uses glibc allocator APIs when jemalloc is not enabled.

## Control Flow
`MemoryUsage::now()` first prefers jemalloc stats when the `jemalloc` feature is enabled outside MSVC. Otherwise Linux GNU builds call `memusage_linux`, Windows builds approximate usage through `GetProcessMemoryInfo` and `PagefileUsage`, and unsupported platforms return zero. Linux glibc probing caches the `mallinfo2` symbol address in an atomic; if unavailable it falls back to `mallinfo`.

## Dependencies
The file uses `cfg_if` for conditional implementation selection. Optional paths depend on `jemalloc_ctl`, `libc`, or `windows-sys` according to the manifest. It uses standard formatting and arithmetic traits for public display and delta operations.

## Integration Points
`profile/src/lib.rs` exposes `MemoryUsage` and `Bytes`, and `StopWatch` captures a starting `MemoryUsage` to report memory deltas in `StopWatchSpan`.

## Risks
Memory usage is allocator- and platform-specific, so values are approximate and not comparable across platforms. `mallinfo` overflows above 2 GB, and the code uses it only when `mallinfo2` is unavailable. The jemalloc path unwraps stats calls, so allocator control failures panic. Unsupported targets silently report zero.

## Test and Build Signals
No local tests are present. Build coverage should include jemalloc, Linux glibc without jemalloc, Windows, and unsupported platform configurations. Runtime signals are formatted byte deltas and plausible nonzero allocation reports where supported.
