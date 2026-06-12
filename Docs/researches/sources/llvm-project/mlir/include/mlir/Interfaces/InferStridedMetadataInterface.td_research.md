# Research: sources/llvm-project/mlir/include/mlir/Interfaces/InferStridedMetadataInterface.td

## Purpose
This TableGen file defines `InferStridedMetadataOpInterface`, enabling operations to participate in analysis of strided metadata bounds for offsets, sizes, and strides.

## Important APIs/Data Structures
The single method is `inferStridedMetadataRanges(ArrayRef<StridedMetadataRange> operands, GetIntRangeFn getIntRange, SetStridedMetadataRangeFn setMetadata, int32_t indexBitwidth)`. It depends on the strided metadata and integer range types from the matching headers.

## Control Flow
The analysis invokes the method with metadata ranges for all operands and a callback for querying integer ranges of supporting values. The op implementation computes result metadata and reports each relevant result or block argument through `setMetadata`.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It references `StridedMetadataRange`, `GetIntRangeFn`, and `SetStridedMetadataRangeFn` from C++ headers.

## Integration Points
View-like tensor/memref operations, shape analyses, and bounds analyses use this interface to propagate layout metadata. The `indexBitwidth` parameter connects metadata inference to target/data-layout index sizing.

## Risks
Implementations must handle unknown operand metadata and dynamic integer ranges conservatively. Rank mismatches or inconsistent offsets/sizes/strides can break downstream joins. The callback-based design means forgetting to set a result silently reduces precision.

## Test/Build Signals
Tests should cover static and dynamic metadata propagation, unknown operand metadata, rank-changing operations, use of `getIntRange`, and index bitwidth-sensitive max ranges. Build success requires generated interface inclusion.
