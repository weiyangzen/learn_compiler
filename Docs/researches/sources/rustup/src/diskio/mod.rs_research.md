# Research: sources/rustup/src/diskio/mod.rs

## Purpose

This module defines rustup's disk IO abstraction for high-throughput package extraction. It hides immediate versus threaded implementations, provides file buffer management, represents queued filesystem operations, supports incremental file writes, and computes memory/thread budgets.

## Important APIs and Data Structures

`FileBuffer` holds either an immediate `Vec<u8>` or a pooled threaded buffer. `IncrementalFile` represents an immediate or threaded receiver. `Kind` identifies directory, complete file, or incremental file operations. `Item` carries path, operation kind, timing, result, and mode. `CompletedIo` reports completed items or chunks. `IncrementalFileState` creates chunk submission callbacks. The `Executor` trait defines `execute`, `dispatch`, `join`, `completed`, `incremental_file_state`, `get_buffer`, and budget queries.

## Control Flow

Callers obtain an executor with `get_executor(ram_budget, thread_count)`. They allocate buffers, create `Item`s, execute them, consume immediate completions, poll `completed`, and finally call `join`. `perform` executes an item by creating a directory, writing a full file, or draining an incremental file receiver. Incremental threaded files use an MPSC channel and empty chunks as EOF; immediate incremental files use shared state and a direct writer.

## Dependencies

It depends on `threaded`, `immediate`, `IoThreadCount`, `effective_limits`, `tracing`, `OpenOptions`, MPSC channels, and rustup size formatting utilities.

## Integration Points

Distribution package extraction uses this module to write thousands of files while balancing memory and syscall latency. `install.rs` initializes rayon thread count using process IO settings, while dist unpacking consumes these executors.

## Risks

Memory accounting is approximate, especially for the threaded executor. Low-memory fallback only applies to default thread counts, not user-specified counts. `write_file_incremental` unwraps channel receive failure based on ownership assumptions. Mode handling is Unix-specific.

## Test/Build Signals

`diskio/test.rs` validates immediate/threaded complete and incremental writes and effective thread fallback. `unpack_ram` logs or clamps invalid `RUSTUP_UNPACK_RAM` values and panics if internal minimum invariants are violated.
