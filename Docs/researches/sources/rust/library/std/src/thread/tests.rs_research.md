# Research: sources/rust/library/std/src/thread/tests.rs

## Purpose
This file contains unit tests for core `std::thread` behavior: naming, spawning, joining, panic payload propagation, parking, timeouts, ids, scoped threads, and minimal Windows stack sizing.

## Important APIs/Data Structures
Tests use `thread`, `Builder`, `Scope`, `ThreadId`, `Arc`, `Barrier`, atomics, channels, `Duration`, and `Instant`. Helper `avoid_copying_the_body` checks closure body movement behavior.

## Control Flow
The tests spawn threads and join or coordinate with channels/barriers. Panic tests verify `JoinHandle::join()` returns the right payload types when unwinding is enabled. Park tests check pre-issued and cross-thread `unpark` tokens. Scoped tests validate drop ordering and borrow acceptance.

## Dependencies
It depends on public and crate-internal thread APIs, `panic_any`, `Any`, synchronization primitives, and libc for platform thread-name truncation checks on GNU Linux and Apple.

## Integration Points
These tests exercise `builder.rs`, `functions.rs`, `current.rs`, `join_handle.rs`, `thread.rs`, `scoped.rs`, and platform thread backends. They are included by `thread/mod.rs` for tests except on Emscripten and WASI.

## Risks
The file warns that broken synchronization can hang buildbots. Several tests depend on timing thresholds, so slow or unusual platforms can cause flakiness. Panic payload tests are ignored when unwinding is not available.

## Test/Build Signals
The tests themselves are the signal: pass/fail indicates whether major thread API contracts hold. Platform cfgs add targeted signals for thread-name truncation, Miri race detection, and Windows minimal stacks.
