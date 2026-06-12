# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ViewLikeInterface.td

## Purpose
This TableGen file defines MLIR interfaces and traits for view-like operations and operations that encode mixed static/dynamic offsets, sizes, and strides. It centralizes common contracts used by tensor and memref view or slice operations.

## Important APIs/Data Structures
- `ViewLikeOpInterface` provides `getViewSource` and `getViewDest`, defaulting the destination to result 0.
- `OffsetSizeAndStrideOpInterface` defines static and dynamic offset/size/stride accessors, mixed `OpFoldResult` accessors, dynamic operand index helpers, equality comparison, `hasUnitStride`, and `hasZeroOffset`.
- The interface verifier delegates to `detail::verifyOffsetSizeAndStrideOp`.
- `DistinctObjectsTrait` marks pointer-like results as non-aliasing when used according to the trait contract.

## Control Flow
Generated accessors combine static integer attributes with dynamic operands by calling `getMixedValues`. Dynamic operand positions are computed from the number of dynamic entries before a given index and from the offset/size/stride operand ordering. Verification checks rank, operand count, sentinel, and non-negative offset/size invariants through the C++ detail verifier.

## Dependencies
The file includes `mlir/IR/OpBase.td` and relies on helpers from `ViewLikeInterface.h`, especially static value utilities and verifier functions. It depends on MLIR shaped type dynamic sentinels and `OffsetSizeAndStrideOpInterface` generated C++ support.

## Integration Points
Ops such as `memref.subview`, `tensor.extract_slice`, and related slice/view operations can implement this interface to share parsing, verification, canonicalization, and comparison utilities. Alias analysis and optimization passes can use `DistinctObjectsTrait` as a no-alias promise for pointer-like results.

## Risks
The operand ordering contract is strict: offsets, then sizes, then strides starting at `getOffsetSizeAndStrideStartOperandIndex`. Wrong rank metadata or static/dynamic sentinel mismatches will make generated helpers select the wrong operands. `DistinctObjectsTrait` creates undefined behavior if runtime accesses through distinct results actually alias.

## Test/Build Signals
ODS generation and verifier tests are key signals. Tests should cover mixed static/dynamic lists, dynamic operand indexing, zero-offset and unit-stride helpers, `isSameAs` with custom comparison functions, and invalid offset/size/stride attribute lengths.
