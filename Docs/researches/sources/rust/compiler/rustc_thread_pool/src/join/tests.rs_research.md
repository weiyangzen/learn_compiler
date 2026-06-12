# Research: sources/rust/compiler/rustc_thread_pool/src/join/tests.rs

## Purpose
Tests the `join` implementation for correctness, panic propagation, migration context reporting, and repeated execution.

## Important APIs/Data Structures
The tests use `join`, `join_context`, `ThreadPoolBuilder`, `unwind::halt_unwinding`, random data from `rand`/`rand_xorshift`, and a `Barrier` to force stealing in a two-thread pool.

## Control Flow
The sort tests run a recursive quicksort with `join` and compare to sequential sorting. Panic tests verify panics from A, B, or both propagate and that B still executes if A panics. Context tests check `FnContext::migrated()` outside a pool and inside a two-thread pool. The overflow test hammers `pool.join` 500,000 times.

## Dependencies
Depends on the join module, thread pool builder, standard synchronization, and random test data generation. Some tests are ignored on wasm/emscripten or non-unwind panic runtimes.

## Integration Points
These tests cover `join/mod.rs`, worker injection through `registry`, panic handling, and `ThreadPool` integration.

## Risks
The ignored one-thread migration test documents a known unresolved behavior. Migration tests can be sensitive to scheduling, so the barrier is important. The repeated join test guards against counter overflow regressions on smaller pointer-width targets.

## Test/Build Signals
Run in the crate unit test suite. Expected signals are sorted output, exact panic messages, correct migration booleans, and no overflow assertion during repeated joins.
