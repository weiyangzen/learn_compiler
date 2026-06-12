# Research: sources/rust/src/tools/rust-analyzer/crates/profile/Cargo.toml

## Purpose
This manifest defines the `profile` crate, a small rust-analyzer utility crate for CPU, memory, instruction, and elapsed-time profiling helpers.

## Important APIs and Data Structures
The manifest exposes a library crate with doctests disabled. Its feature surface is `cpu_profiler` for gperftools integration and `jemalloc` for allocator-backed memory accounting through `tikv-jemalloc-ctl`.

## Control Flow
Build configuration is platform- and feature-driven. Base dependencies provide conditional compilation support. Linux x86, x86_64, and aarch64 builds receive `perf-event` for instruction counting. Linux GNU builds receive `libc` for allocator introspection. Windows builds receive `windows-sys` process status APIs. Optional features enable additional code paths in the Rust sources.

## Dependencies
Direct dependencies are `cfg-if`, optional `tikv-jemalloc-ctl`, target-specific `perf-event`, target-specific `libc`, and target-specific `windows-sys`. Workspace package metadata and lint configuration are inherited from the repository workspace.

## Integration Points
The feature names are consumed by `profile/src/lib.rs`, `memory_usage.rs`, `stop_watch.rs`, and `google_cpu_profiler.rs`. Downstream rust-analyzer crates can opt into profiling by depending on this crate and enabling relevant features.

## Risks
The `cpu_profiler` feature requires an external native profiler library linked as `profiler`, so enabling it without gperftools can break builds or runtime startup. Platform-specific dependency gates must match the `cfg` gates in source files. The pinned `perf-event = "=0.4.8"` constrains upgrades.

## Test and Build Signals
The manifest disables doctests and relies on normal crate tests/builds. Successful platform builds verify that target-specific dependencies line up with the conditional code. Feature builds should be checked with and without `cpu_profiler` and `jemalloc`.
