# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/VectorContractToFMA.cpp

## Purpose

`VectorContractToFMA.cpp` implements the basic X86 vector outer-product lowering from F32 `vector.contract` to a broadcast plus `vector.fma`. It targets contractions where one input side is effectively scalar along the result vector dimension.

## Important APIs/data structures

- `VectorContractToFMA` is an `OpRewritePattern<vector::ContractionOp>`.
- The pattern filters on `vector::CombiningKind::ADD`.
- It inspects `VectorType` shapes for lhs, rhs, and accumulator, collecting non-unit dimensions to determine which side must be broadcast.
- It emits `vector::ShapeCastOp`, `vector::BroadcastOp`, and `vector::FMAOp`.
- The public entry point is `x86::populateVectorContractToFMAPatterns()`.

## Control Flow

The matcher accepts only F32 lhs element type, F32 vector accumulator type, and exactly one non-unit dimension across either lhs or rhs. If both lhs and rhs have non-unit dimensions, or neither has the required single non-unit side, it rejects the contraction.

For a non-unit rhs, it shape-casts lhs to `vector<1xf32>`, shape-casts rhs and accumulator to the flattened non-unit vector type, broadcasts lhs to the rhs vector type, emits `vector.fma`, casts the result back to the original accumulator type, and replaces the contraction. The non-unit lhs path is symmetrical: rhs is shape-cast to `vector<1xf32>`, broadcast to lhs length, and used as the second FMA operand.

## Dependencies

This file depends on MLIR vector IR, vector utilities, the X86 transform header, X86 dialect declaration, pattern rewriting, pass support, and greedy rewrite driver headers. It does not use X86-specific operations directly; it produces standard vector dialect operations that downstream vector/X86 lowering can legalize.

## Integration Points

The pattern is exposed through `populateVectorContractToFMAPatterns()` for X86 transform pipelines. It is the scalar-F32 counterpart to the BF16 packed and dot-product-specific contraction lowerings in the same directory. It expects upstream canonicalization/vectorization to present unit-dimension outer products and downstream lowering to map `vector.fma` and broadcasts to target instructions.

## Risks

The rewrite only checks lhs element type for F32 before using rhs and accumulator types, so mixed malformed IR should rely on verifier guarantees or fail later. The transformation assumes flattening to the single non-unit dimension preserves the intended contraction semantics. It rejects legitimate larger contractions and does not handle integer, BF16, or multiple non-unit dimensions.

## Test/build signals

Build signals include successful compilation of X86 transforms with vector dialect support. Test signals should verify both lhs-unit and rhs-unit paths, rejection of non-ADD contractions, non-F32 inputs, non-vector accumulators, and shapes with too many or too few non-unit dimensions. Positive checks should show shape casts, a broadcast, one `vector.fma`, and replacement with the original accumulator shape.
