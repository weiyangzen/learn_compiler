# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ViewLikeInterface.h

## Purpose
This header provides C++ support for view-like and offset/size/stride-style operations. It includes generated interface declarations and declares helpers for verification, parsing/printing mixed static-dynamic index lists, and folding dynamic constants into static attributes.

## Important APIs/Data Structures
- `detail::verifyOffsetSizeAndStrideOp`, `sameOffsetsSizesAndStrides`, and `getNumDynamicEntriesUpToIdx` back the generated interface defaults.
- `SliceBoundsVerificationResult` carries in-bounds verification success and an optional diagnostic string.
- `verifyInBoundsSlice` checks static or mixed offsets, sizes, and strides against a shaped value.
- `OpWithOffsetSizesAndStridesConstantArgumentFolder` rewrites constant dynamic operands into static offset/size/stride attributes.
- `printDynamicIndexList`, `parseDynamicIndexList`, and `verifyListOfOperandsOrIntegers` implement custom assembly-format support.
- `OpTrait::DistinctObjectsTrait` declares the C++ trait matching the TableGen trait.

## Control Flow
Canonicalization patterns copy mixed offsets, sizes, and strides, fold constant dynamic index operands, verify the resulting slice is in bounds, compute the new result type, create a replacement op, and invoke a caller-provided cast hook. Parser and printer helpers convert between SSA operands plus dense integer attributes and a compact mixed textual list.

## Dependencies
The header depends on static value utilities, builders, builtin attributes/types, op implementation, and pattern rewriting. It includes the generated `ViewLikeInterface.h.inc` before defining additional helper functions and traits.

## Integration Points
Memref and tensor view/slice ops use these helpers for verifiers, parsers, printers, canonicalizers, and traits. Transformations that compare or fold subviews can use the mixed value and in-bounds utilities without duplicating static/dynamic list handling.

## Risks
Only statically known slice bounds are verified, so dynamic cases remain conservative. Constant folding must not create an op whose result type no longer matches the slice semantics. Parser/printer APIs must stay symmetric, especially for typed dynamic operands and scalable vector indices.

## Test/Build Signals
Tests should cover custom dynamic index list parsing/printing, scalable index flags, operand/attribute count mismatches, in-bounds and out-of-bounds static slices, constant argument folding, and distinct object trait parsing. Build signals include generated interface compilation and canonicalizer users.
