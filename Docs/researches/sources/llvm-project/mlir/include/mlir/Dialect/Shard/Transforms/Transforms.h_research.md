# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shard/Transforms/Transforms.h

## Purpose
Declares lower-level Shard transformation pattern population and helper builders for process indexing and collective group-size computations.

## Important APIs/data structures
- Pattern population/registration pairs exist for `process_multi_index`, `all_slice`, and general all-op lowering.
- `createCollectiveProcessGroupSize` builds an index value for a collective group size over selected grid axes.
- `createProcessLinearIndex` overloads build linear process indices either from the current process or from a provided multi-index.

## Control flow
Lowering passes create rewrite patterns using a `SymbolTableCollection` to resolve grid symbols, register dependent dialects, and then rewrite Shard high-level ops into lower-level arithmetic/control/tensor operations.

## Dependencies
Depends on Shard ops, builtin types, values, LLVM array refs, rewrite pattern sets, symbol table collection, dialect registry, and implicit-location builders.

## Integration points
Used by Shard transform implementations and partition/communication lowering pipelines.

## Risks
Grid symbol resolution and dynamic grid dimensions affect generated index arithmetic. Incorrect axis ordering changes process linearization and collective group sizes.

## Test/build signals
Tests should check process multi-index lowering, linear-index arithmetic for full and subset axes, all-slice/all-op lowerings, and dependent dialect registration.
