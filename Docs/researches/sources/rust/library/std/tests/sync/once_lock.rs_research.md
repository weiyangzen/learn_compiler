# Research: sources/rust/library/std/tests/sync/once_lock.rs

## Purpose
This file tests `OnceLock` initialization, mutation before initialization, dropping initialized and empty cells, cloning, fallible initialization, trait bounds, macro evaluation patterns, leak avoidance, and drop checking.

## Important APIs/Data Structures
It uses `OnceLock`, `AtomicUsize`, `SeqCst`, channels, `panic`, and threads. `spawn_and_wait` runs closures in a spawned thread. Several tests use boxed values and drop counters to observe ownership behavior.

## Control Flow
Threaded tests initialize a `OnceLock` from another thread and then read it from the parent. Mutation tests use `get_mut` before and after setting. Drop tests count drops for initialized values and ensure empty cells do not drop. `get_or_try_init` tests error retry behavior. Conversion tests cover `From`, `PartialEq`, `into_inner`, and `Send + Sync`. The macro-style test ensures lazy expressions evaluate once. The partially constructed boxes test panics during initialization and verifies no leaked allocations remain.

## Dependencies
It depends on thread support for cross-thread initialization, panic unwinding for retry/leak tests, and atomics/channels for observation.

## Integration Points
`OnceLock` sits between `Once` synchronization and owned value storage. These tests connect it to trait implementations, drop checking, fallible initialization, and panic cleanup.

## Risks
Initialization races can expose partially constructed values if ordering is wrong. Panic during initialization must not mark the cell initialized or leak allocations. Drop behavior must distinguish empty and initialized states.

## Test/Build Signals
Atomic counters, `into_inner` results, equality checks, trait assertions, and leak/drop counters are the main signals. No-thread and no-unwind cfgs skip target-incompatible tests.
