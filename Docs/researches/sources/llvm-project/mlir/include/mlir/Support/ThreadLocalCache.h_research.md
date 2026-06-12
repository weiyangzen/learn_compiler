# Research: sources/llvm-project/mlir/include/mlir/Support/ThreadLocalCache.h

## Purpose
This header defines `ThreadLocalCache`, a way to give each thread its own cache object while the cache owner has normal non-static lifetime.

## Important APIs/Data Structures
`ThreadLocalCache<ValueT>` owns a shared `PerInstanceState`. A thread-local `CacheType` maps each per-instance state pointer to an `Observer`. `Owner` owns a per-thread `ValueT` and writes through a shared pointer/flag pair so stale thread-local entries can be invalidated. Public access is through `get`, `operator*`, and `operator->`.

## Control Flow
When a thread calls `get`, it looks up the current cache instance in the thread-local map. If a live value exists, it is returned. Otherwise the instance state creates a new `Owner`, the observer is linked to the state, expired entries in the thread-local map are cleared, and the new value is returned.

## Dependencies
It depends on `LLVM.h`, LLVM dense maps, managed-static/thread-local support, mutexes, atomics, smart pointers, and small vectors.

## Integration Points
This supports high-contention caches in MLIR infrastructure where each owning object wants per-thread state without global static lifetime.

## Risks
Lifetime is subtle: thread-local destructors and owner destructors coordinate through weak/shared pointers. Moving and copying the cache are disabled. `ValueT` must be default constructible. The map cleanup is intentionally same-thread only.

## Test/Build Signals
Tests should access one cache from multiple threads, destroy caches before thread exit, destroy threads before caches, verify each thread sees a distinct `ValueT`, and run under thread sanitizer.
