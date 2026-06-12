# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/prime_caches.rs

## Purpose
This file proactively warms expensive rust-analyzer caches so first interactive IDE requests do not pay all lazy computation costs. It primes crate def maps, import maps, semantic trait implementation data, and module symbol indexes in parallel.

## Important APIs/data structures
`ParallelPrimeCachesProgress` reports currently indexing crate names, total crates, completed crates, and a work-type label. `parallel_prime_caches` is the main API. Internally, `ParallelPrimeCacheWorkerProgress` reports begin/end events and cancellation. Work channels partition def-map, import-map, sema, and symbol-index tasks.

## Control flow
The function computes reverse crate dependencies and outstanding dependency counts, starts worker threads, and enqueues dependency-ready leaf crate def maps. Workers use a biased channel select that prefers def-map work, then sema/import/symbol work. When a def map finishes, the coordinator marks dependent crates ready, schedules semantic priming for that crate, schedules import maps for lang crates, and schedules module symbol indexes for local crates. Progress callbacks run throughout, and salsa cancellation is caught in workers then rethrown on the coordinator.

## Dependencies
The module depends on `base_db::all_crates`, HIR def maps, trait impls, import maps, symbol indexes, salsa cancellation, crossbeam channels, rustc hash maps, and `stdx::thread`.

## Integration points
Server startup or workspace loading code can call `parallel_prime_caches` with a progress callback to improve later goto-definition, completion, and symbol-search latency.

## Risks
Thread scheduling must avoid blocking on def maps whose dependencies are not ready; the dependency scheduler is central to that. Worker threads are allowed to leak. Import maps are only primed for lang crates and symbol indexes only for local crates, so dependency symbol search can still be cold depending on configuration.

## Test/build signals
There are no local tests. Runtime signals are progress callback sequences, cancellation propagation, and observed latency improvements in interactive features.
