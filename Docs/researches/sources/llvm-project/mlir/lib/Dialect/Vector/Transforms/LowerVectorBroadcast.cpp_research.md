# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorBroadcast.cpp

## Purpose
This file progressively lowers `vector.broadcast` with vector operands into smaller broadcasts plus extract/insert operations. Scalar-to-vector broadcast is considered already low-level enough and is not rewritten.

## Important APIs/data structures
- `BroadcastOpLowering` rewrites `vector::BroadcastOp`.
- Uses `VectorType::Builder(...).dropDim(0)` for lower-rank result types.
- Uses `ub::PoisonOp` for aggregate initialization.
- Uses `vector::ExtractOp`, recursive `vector::BroadcastOp`, and `vector::InsertOp`.
- `populateVectorBroadcastLoweringPatterns` exports the pattern.

## Control Flow
The pattern rejects scalar sources. For rank-1 destinations with vector sources, it extracts a scalar and emits a scalar broadcast. If the source rank is lower than the destination rank, it broadcasts to one lower rank and duplicates that vector across the outer dimension. If ranks match, it finds the first dimension with mismatched size and recursively stretches there.

## Dependencies
It includes MemRef, UB, Vector IR, lowering declarations, vector rewrite patterns, vector utilities, built-in types, and type utilities. The core emitted IR is arith/vector/UB.

## Integration Points
The population hook is used by `ApplyLowerBroadcastPatternsOp` in `VectorTransformOps.cpp` and can be composed with shape-cast, transfer, and contraction lowerings that introduce broadcasts.

## Risks
The pattern cannot unroll a non-leading stretch when the outer destination dimension is scalable; it returns failure because it would need loop-based lowering. This can leave broadcasts for later target-specific lowering. Recursive expansion may increase IR size for large fixed dimensions.

## Test/build signals
Tests should check scalar broadcasts are left alone, lower-rank vector broadcasts duplicate through inserts, same-rank stretch rewrites correctly, and scalable unsupported cases remain unmatched.
