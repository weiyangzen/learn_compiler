# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorMask.cpp

## Purpose
This file lowers vector mask construction ops and unwraps `vector.mask` around side-effecting maskable ops by moving the mask onto the nested operation.

## Important APIs/data structures
- `CreateMaskOpLowering` progressively lowers high-rank `vector.create_mask` with comparisons, selects, and inserts.
- `ConstantMaskOpLowering` lowers `vector.constant_mask`, including 0-D and 1-D constants and recursive high-rank insertion.
- `MaskOpRewritePattern<SourceOp>` dispatches from `vector.mask` to a nested `MaskableOpInterface` operation of a requested type.
- `MaskedTransferReadOpPattern`, `MaskedTransferWriteOpPattern`, and `MaskedGatherOpPattern` rewrite masked side-effecting ops.
- `LowerVectorMaskPass` applies side-effecting-op lowering plus `MaskOp` canonicalization.
- `createLowerVectorMaskPass` and population hooks export pass/pattern construction.

## Control Flow
Mask construction lowering recursively reduces rank until 0-D/1-D cases become constants. Side-effect lowering first matches a `vector.mask`, then verifies its nested operation type. Transfer read rejects vector-mask passthrough because transfer read expects scalar padding. Transfer write and gather replace the outer mask operation with an equivalent masked operation, using zero passthrough for gather when none is supplied.

## Dependencies
The file depends on Arith, Func, Vector IR, lowering patterns, generated pass declarations, pattern matching, and greedy rewrite infrastructure.

## Integration Points
The mask lowering patterns are used both by transform ops and the `LowerVectorMaskPass`. They rely on Vector maskable/masking interfaces and prepare masked transfer/gather operations for later transfer or gather lowering.

## Risks
Leading scalable dimensions cannot be unrolled in high-rank mask construction. Transfer read passthrough is not lowered unless it can be represented by the nested op's scalar padding contract. The side-effect patterns must replace the `vector.mask`, not the nested op, to preserve IR structure correctly.

## Test/build signals
Tests should include create/constant mask lowering across ranks, scalable-dimension non-matches, masked transfer read/write, masked gather with/without passthrough, and pass pipeline behavior.
