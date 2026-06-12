# Research: sources/llvm-project/mlir/include/mlir/Support/CyclicReplacerCache.h

## Purpose
This header provides caching utilities for recursive replacement functions that may encounter cycles in their input graph.

## Important APIs/Data Structures
`CyclicReplacerCache<InT, OutT>` manages standalone and context-dependent replacement caches. `CacheEntry` represents either a resolved cached result or an unresolved entry that must be resolved before destruction. `CycleBreakerFn` can produce a replacement when a repeated input is detected. `CachedCyclicReplacer` wraps a replacer function and a cycle breaker into a callable cached replacer.

## Control Flow
A recursive replacer calls `lookupOrInit(element)`. If a cached result exists, it returns immediately. Otherwise the cache pushes a replacement frame and returns an unresolved entry. Recursive repeats invoke the cycle breaker and mark dependencies. When the caller computes a result, it calls `resolve`, which finalizes caches, propagates dependency frames, and purges dependent entries that are no longer valid.

## Dependencies
It depends on LLVM `DenseMap`, `DenseSet`, `SmallVector`, and standard `function`, `optional`, and ordered `set`.

## Integration Points
This is useful for IR or type conversion routines that replace graph-like structures where recursive references can otherwise cause infinite recursion.

## Risks
Unresolved entries must be resolved in strict LIFO order. Cycle breaker callbacks must not recurse through the same cache. The cache assumes inputs and outputs are cheap to copy and hash. Illegal cycles eventually assert rather than recovering.

## Test/Build Signals
Tests should cover acyclic caching, self cycles, multi-element cycles, deferred cycle breaking, dependent cache invalidation, assertion paths for unresolved entries, and `CachedCyclicReplacer` wrapper behavior.
