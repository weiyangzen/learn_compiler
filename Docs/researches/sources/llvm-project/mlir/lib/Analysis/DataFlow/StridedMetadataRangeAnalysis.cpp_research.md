# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/StridedMetadataRangeAnalysis.cpp

## Purpose
Implements sparse range inference for strided memref metadata such as offsets, sizes, and strides.

## Important APIs/data structures
`getEntryStateImpl` creates a `StridedMetadataRange` from a value type and index bitwidth. `StridedMetadataRangeAnalysis` works with `StridedMetadataRangeLattice` and delegates operation-specific inference to `InferStridedMetadataOpInterface`.

## Control Flow
Entry state for non-ranked or non-memref values is top metadata with no dimensions. Ranked memrefs start with max ranges refined by static offset, static shape sizes, and static strides when available from the type. Operation visits set all results to entry states if the op lacks the inference interface. Interface ops receive operand metadata ranges plus a callback to query integer ranges, then join inferred metadata into result lattices.

## Dependencies
Depends on strided metadata range analysis headers, integer range analysis, indexing utilities, MLIR operation/value APIs, debug string helpers, and `InferStridedMetadataOpInterface`.

## Integration Points
Memref/view-like dialect operations can implement strided metadata inference to feed transformations requiring layout bounds. The analysis composes with integer range analysis for dynamic index metadata.

## Risks
The entry-state helper has a TODO to generalize through a type interface and currently assumes memref-like types. It casts ranked base memrefs to `MemRefType` for stride/offset extraction. Dynamic metadata remains top unless inferred by operations.

## Test/build signals
Tests should cover static offset/size/stride refinement, dynamic dimensions, unranked or non-memref values, interface-based metadata inference, integer range query integration, and invalid index bitwidth assertions.
