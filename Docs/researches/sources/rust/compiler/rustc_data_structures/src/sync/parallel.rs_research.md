# Research: sources/rust/compiler/rustc_data_structures/src/sync/parallel.rs

## Purpose
This module provides parallel execution helpers that run with Rayon/rustc thread pool in dynamic thread-safe mode and deterministic serial fallbacks otherwise.

## Important APIs/Data Structures
APIs include `parallel_guard`, `spawn`, `par_fns`, `par_join`, `par_for_each_in`, `try_par_for_each_in`, `par_map`, and `broadcast`. `ParallelGuard` stores the first relevant panic in a mutex-wrapped dynamic send/sync box.

## Control Flow
`parallel_guard` catches panics during a parallel section and resumes unwinding after all work completes. Parallel helpers check `mode::check_dyn_thread_safe()` for a `FromDyn` proof; with proof they use `rustc_thread_pool`, otherwise they execute serially through the same guard. Slice-based work is chunked into at most 128 groups, with the first group run on the current thread.

## Dependencies
The module depends on `rustc_thread_pool`, `parking_lot::Mutex`, panic APIs, `FatalErrorMarker`, and dynamic marker wrappers.

## Integration Points
Compiler passes use these helpers for deterministic parallelism while sharing one code path with serial builds. Panic handling is designed to keep fatal diagnostics from being hidden by nondeterministic worker panics.

## Risks
`try_par_for_each_in` may return a nondeterministic error when multiple workers fail. Parallel execution collects iterators into vectors before processing, which can increase memory use. Closures and results must satisfy dynamic send/sync bounds.

## Test/Build Signals
No local tests are present; behavior is validated through parallel compiler test suites and deterministic diagnostic tests.
