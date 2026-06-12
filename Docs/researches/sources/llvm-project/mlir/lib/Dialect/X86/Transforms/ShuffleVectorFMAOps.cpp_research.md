# Research: sources/llvm-project/mlir/lib/Dialect/X86/Transforms/ShuffleVectorFMAOps.cpp

## Purpose
This file implements a rewrite that reorders eligible `vector.fma` operations with X86 AVX producer operands so FMAs are grouped by odd/even packed-index conversion patterns. The goal is to improve ordering for later X86-specific lowering or scheduling.

## Important APIs/data structures
- `validateFMAOperands` accepts AVX packed conversion or broadcast producer ops that have one use.
- `validateVectorFMAOp` checks that an FMA has a packed-even conversion on one side, eligible one-use X86 producers on both sides, same-block placement, one FMA result user, and same-block consumer.
- `moveFMA` moves producer ops and the FMA before its consumer, with special handling when the direct consumer is a one-use `vector.shape_cast`.
- `ShuffleVectorFMAOps` is the rewrite pattern registered by `populateShuffleVectorFMAOpsPatterns`.

## Control Flow
The pattern matches an eligible FMA, scans following operations in the same block for later eligible FMAs, stops at the next dependent FMA boundary, appends the original FMA to the reorder list, then moves each FMA and its producers before their consumer. It fails if no later eligible FMA is found, which avoids rewriting an already-grouped or isolated FMA.

## Dependencies
The file depends on Vector IR, X86 transform and dialect headers, pattern matching, pass headers, and the greedy rewrite driver headers. The pass headers are included for transform context even though this file exposes only pattern population.

## Integration Points
The pattern is exposed through `x86::populateShuffleVectorFMAOpsPatterns` and through the X86 transform dialect operation that forwards to it. It expects producer ops from the X86 AVX namespace and operates on Vector dialect `FMAOp`/`ShapeCastOp`.

## Risks
The rewrite physically moves operations, so same-block and one-use constraints are essential for dominance and semantics. The scan logic is heuristic and only handles a limited single-consumer case. Moving through `shape_cast` assumes that shape cast is pure and one-use. Incorrect grouping could change live ranges or scheduling in unexpected ways.

## Test/build signals
Tests should verify FMA reordering for odd/even packed conversion sequences, no-op behavior for already shuffled sequences, rejection of multi-use producers/results, cross-block users, and shape-cast consumer handling. Build validation comes from `MLIRX86Transforms`.
