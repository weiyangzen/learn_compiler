# Research: sources/llvm-project/mlir/include/mlir/Dialect/X86/Utils/X86Utils.h

## Purpose
This header declares utility functions for X86 vector contraction layout analysis and shuffle rewrites, especially around VNNI-packed layouts and read/write tracing.

## Important APIs/Data Structures
`isInVnniLayout` checks whether an operation and indexing maps represent VNNI layout, optionally constrained by a blocking factor. `validatePairVectorContract` validates two vector contractions as a pair for VNNI packing. `traceToVectorReadLikeParentOperation` and `traceToVectorWriteLikeUserOperation` walk dataflow to vector transfer/load and transfer/store operations while respecting loop yields and layout-transforming stop points. `shuffleAfterReadLikeOp` and `shuffleBeforeWriteLikeOp` rewrite accumulator layout around memory operations.

## Control Flow
The declared tracing helpers walk backward or forward through value use-def chains. The shuffle helpers are called by patterns after validating contraction pairs and then use `PatternRewriter` to update IR.

## Dependencies
The header depends on Vector IR, pattern matching, values, logical results, LLVM `ArrayRef`, and standard optional/string/cstdint. It forward declares `AffineMap` and `Operation`.

## Integration Points
X86 lowering patterns for BF16/VNNI-style contraction packing use these utilities to reason about layout around vector contractions and memory operations. They complement the pattern entry points in `X86/Transforms.h`.

## Risks
Dataflow tracing must avoid crossing layout-changing operations unsafely and must reject ambiguous multiple-user cases. Pair validation depends on constant index differences and shared source buffers; accepting invalid pairs can corrupt packing semantics.

## Test/Build Signals
Build requires definitions for all declared utilities. Tests should include positive and negative VNNI layout checks, paired contraction validation, tracing through `scf.for` iter args/yields, and shuffle rewrites around vector read/write-like operations.
