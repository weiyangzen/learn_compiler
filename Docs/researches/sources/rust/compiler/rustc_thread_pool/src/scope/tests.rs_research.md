# Research: sources/rust/compiler/rustc_thread_pool/src/scope/tests.rs

## Purpose
Tests fork-join scope behavior, including completion, nested spawning, tree mutation, stack usage, panic propagation, ordering modes, lifetime constraints, and scoped broadcast.

## Important APIs/Data Structures
The tests use `scope`, `scope_fifo`, `Scope`, `ScopeFifo`, `ThreadPoolBuilder`, `AtomicUsize`, `Mutex`, `Barrier`, random tree generation, and `unwind::halt_unwinding`.

## Control Flow
Basic tests spawn tasks and verify counters/results after scope return. Recursive tests create divide-and-conquer jobs and nested tree updates. Panic tests ensure spawned jobs still execute and panics propagate after completion. Ordering macros build one-thread pools to observe LIFO/FIFO behavior. Lifetime tests check static and mixed lifetime scope signatures. Broadcast tests spawn per-worker jobs inside scopes and validate counts/barriers/panic propagation.

## Dependencies
Depends on scope implementation, thread-pool builder, random number generation, standard synchronization, and panic unwinding. Some tests are ignored on wasm/emscripten or non-unwind panic runtimes.

## Integration Points
These tests exercise `scope/mod.rs`, registry scheduling, heap jobs, count latches, broadcast integration, and public `ThreadPool` scope methods.

## Risks
Several ordering tests are ignored and therefore do not actively guard behavior. Stack-growth measurement uses unsafe address comparisons and tolerance, so it is platform-sensitive. Broadcast barrier tests can hang if scoped broadcast accounting regresses.

## Test/Build Signals
Expected signals are exact counter values, propagated panic results, stable stack-growth ratio, and no hangs. Ignored ordering tests remain documentation of intended behavior rather than active CI coverage.
