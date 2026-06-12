# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToSCF/VectorToSCF.h

## Purpose

`VectorToSCF.h` declares options, patterns, and pass factory support for lowering vector transfer operations to SCF, affine, memref, tensor, and function-style constructs.

## Important APIs and Data Structures

The main data structure is `VectorTransferToSCFOptions` with fields `targetRank`, `lowerTensors`, `unroll`, and `lowerScalable`, plus builder-style setters. Public APIs are `populateVectorToSCFConversionPatterns(RewritePatternSet &, const VectorTransferToSCFOptions &)` and `createConvertVectorToSCFPass(const VectorTransferToSCFOptions &)`.

## Control Flow

The lowering progressively converts N-D vector transfers to lower-rank transfers using temporary buffers, `vector.type_cast`, and loops. It can repeat until a target rank is reached, optionally lower tensor transfers, fully unroll loops, or add scalable-vector-specific loop lowering.

## Dependencies

The header includes `mlir/IR/PatternMatch.h` and generated pass declarations. Semantic dependencies include Vector transfers, SCF loops, affine loops/maps, memref allocation/casts, tensor operations, and function support.

## Integration Points

This conversion is often used before Vector-to-LLVM when high-rank vector transfers need to be expressed in simpler loops and lower-rank transfers.

## Risks

Temporary buffer creation and loop generation must preserve bounds, masks, and tensor/memref semantics. Full unrolling can cause code growth. Scalable vector lowering interacts with unrolling and target rank.

## Test and Build Signals

Build signals include options and pass factory compilation. Test signals include high-rank vector transfer reads/writes lowering stepwise to the configured target rank with correct behavior for memrefs, tensors, masks, unrolling, and scalable vectors.
