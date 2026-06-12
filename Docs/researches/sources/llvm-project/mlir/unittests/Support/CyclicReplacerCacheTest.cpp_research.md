# Research: sources/llvm-project/mlir/unittests/Support/CyclicReplacerCacheTest.cpp

## Purpose
`CyclicReplacerCacheTest.cpp` tests `CachedCyclicReplacer` and `CyclicReplacerCache` behavior for recursive replacement functions, cycle pruning, cache reuse, and graph cycle breaking.

## Important APIs and Data Structures
`CachedCyclicReplacer`, `CyclicReplacerCache`, cache entries with `lookupOrInit`, `get`, `wasRepeated`, and `resolve`, plus LLVM `SetVector` and deterministic STL maps/sets.

## Control Flow
Simple tests cover nonrecursive and in-place recursive replacement. The chain fixture maps integers through a cyclic successor relation and checks that cycle breakers prune recursion while cache hits reduce invocation counts. The graph fixture converts cyclic directed graphs into acyclic pruned graphs with recursion IDs and compares deterministic serialized output for single, dual, nested, and dual-nested cycles.

## Dependencies
Depends on MLIR cyclic replacer cache support, MLIR LLVM helpers, LLVM `SetVector`, GoogleMock, and STL containers.

## Integration Points
The cache supports algorithms that recursively replace cyclic structures such as types, attributes, graph nodes, or IR-related dependency objects.

## Risks
Incorrect repeated-entry handling can recurse forever, cache incomplete results, or merge distinct recursion sites. Deterministic output relies on ordered containers in the tests.

## Test and Build Signals
Passing `CachedCyclicReplacer*` tests confirms recursion pruning and cache resolution behavior for scalar, vector, and graph-shaped replacements.
