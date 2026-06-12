# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/IR/MemoryAccessOpInterfaces.td

## Purpose
Defines generic MemRef operation interfaces for memory accesses whose indexing can be rewritten without changing semantics. The interfaces support transforms such as folding aliases, reindexing subviews, and linearizing memory accesses across in-tree and out-of-tree ops.

## Important APIs/data structures
`IndexedAccessOpInterface` exposes `getAccessedMemref`, `getIndices`, `getAccessedShape`, `updateMemrefAndIndices`, and `hasInboundsIndices`. `IndexedMemCopyOpInterface` exposes source/destination memrefs and indices, `setMemrefsAndIndices`, and source/destination inbounds predicates.

## Control flow
The file is declarative TableGen. Generated interface methods are invoked by transformations; generated verifiers call `memref::detail::verifyIndexedAccessOpInterface` and `verifyIndexedMemCopyOpInterface`.

## Dependencies
It includes `mlir/IR/OpBase.td` and relies on C++ types such as `TypedValue<MemRefType>`, `Operation::operand_range`, `RewriterBase`, `ValueRange`, and `SmallVector`.

## Integration points
The interfaces are consumed by MemRef alias-folding, extract-address-computation, NVGPU external models, and other memory rewrites that need a uniform way to substitute memref/index pairs while preserving accessed memory locations.

## Risks
The central risk is semantic overgeneralization. `getAccessedShape` is needed because some operations depend on trailing dimension strides; ignoring it can make reindexing invalid. Default inbounds predicates return true, so implementers whose indices may be out of bounds must override them.

## Test/build signals
Signals include generated interface compilation, verifier failures for rank/index mismatches, and transformation tests that fold `subview`, `expand_shape`, `collapse_shape`, and GPU memory ops through these interfaces.
