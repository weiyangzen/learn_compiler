# Research: sources/llvm-project/mlir/lib/Conversion/VectorToSCF/VectorToSCF.cpp

## Purpose

This file implements MLIR lowering from Vector dialect transfer and print operations to SCF-centered IR. Its main job is to progressively decompose `vector.transfer_read` and `vector.transfer_write` into lower-rank transfers wrapped by `scf.for`/`scf.if`, or into fully unrolled scalar/vector operations, until the requested target vector rank is reached. It also lowers difficult 1-D transfer cases to scalar loop loads/stores and decomposes `vector.print` on vectors into scalar prints.

## Important APIs/data structures

- `populateVectorToSCFConversionPatterns` is the public pattern population entry point. It chooses buffered progressive lowering, unrolled lowering, scalable lowering, and 1-D scalarization based on `VectorTransferToSCFOptions`.
- `createConvertVectorToSCFPass` builds `ConvertVectorToSCFPass`, which first lowers vector transfer permutation maps and then applies this file's patterns greedily.
- `VectorToSCFPattern<OpTy>` carries `VectorTransferToSCFOptions` and centralizes the tensor-lowering guard.
- `kPassLabel` marks transfers that are in the middle of buffered progressive lowering.
- `BufferAllocs` holds temporary data and mask buffers used by the non-unrolled N-D path.
- `Strategy<TransferReadOp>` and `Strategy<TransferWriteOp>` encode read/write-specific behavior for buffered lowering.
- `Strategy1d<TransferReadOp>` and `Strategy1d<TransferWriteOp>` encode read/write-specific behavior for scalar 1-D lowering.

## Control Flow

The pass constructs options from pass flags, runs `populateVectorTransferPermutationMapLoweringPatterns`, then applies this file's rewrite patterns greedily.

For N-D buffered lowering, the preparation patterns allocate a scalar memref buffer whose element is the original vector type, label the transfer with `kPassLabel`, and store or reload the vector through the buffer. `TransferOpConversion` then repeatedly unpacks one leading vector dimension: it casts the buffer to expose one more memref dimension, builds an `scf.for` over that dimension, generates in-bounds and mask checks, creates a new lower-rank transfer, updates masks as needed, and erases or replaces the previous transfer. Tensor `transfer_write` carries the evolving tensor as an `scf.for` iter_arg.

For N-D unrolled lowering, `UnrollTransferReadConversion` and `UnrollTransferWriteConversion` expand the leading vector dimension into compile-time constants. Reads build or reuse an aggregate vector and insert each lower-rank transfer result. Writes extract slices and emit lower-rank transfer writes. These patterns reject leading scalable dimensions because their iteration count is not statically known.

For 1-D lowering, `TransferOp1dConversion` applies only to memref-backed rank-1 vector transfers that are not simple minor-identity unit-stride cases. It emits a loop over vector lanes, using scalar `memref.load` plus `vector.insert` for reads or `vector.extract` plus `memref.store` for writes.

`ScalableTransposeTransferWriteConversion` handles a rank-2 scalable transpose write shape by looping over the scalable leading dimension and reconstructing fixed-width slices. `DecomposePrintOpConversion` flattens printable vectors when needed, creates nested loops, prints punctuation, and extends odd integer widths to more backend-friendly sizes before scalar printing.

## Dependencies

The file depends on Affine, Arith, MemRef, SCF, and Vector dialect IR plus Vector transform utilities and the greedy rewrite driver. It uses `mlir/Conversion/VectorToSCF/VectorToSCF.h` for the public options and entry points, `mlir/Conversion/Passes.h.inc` for generated pass definitions, and LLVM ADT utilities for sequence and product handling.

## Integration Points

- Consumers call `populateVectorToSCFConversionPatterns` to add rewrites into a larger conversion pipeline.
- The pass entry point is `createConvertVectorToSCFPass`.
- Later lowering pipelines are expected to handle the resulting SCF, MemRef, Affine, Arith, and lower-rank Vector operations.
- The 1-D path deliberately avoids lowering cases that `ConvertVectorToLLVM` can handle with direct vector load/store lowering.

## Risks

- Buffered lowering assumes an enclosing `AutomaticAllocationScope`; missing scope is asserted, not gracefully diagnosed.
- Progressive lowering relies on `kPassLabel`, exact temporary buffer use shapes, and greedy rewrite ordering. Unexpected users around the temporary buffers could break assumptions.
- Leading scalable dimensions are unsupported in several paths, except for the explicit scalable transpose write and 1-D loop-bound handling.
- Mask propagation is subtle because a mask dimension may correspond to a transfer dimension, a broadcast, or a prior unpacking step.
- Tensor transfer writes require correct loop-carried state; mistakes can silently lose tensor updates.
- `vector.print` lowering rejects multi-dimensional scalable vectors and includes backend-motivated integer extension behavior.

## Test/build signals

The file should be built as part of the MLIR VectorToSCF conversion library and depends on generated conversion pass declarations. Useful test signals include MLIR conversion tests for masked and unmasked transfer reads/writes, tensor transfer writes, full unrolling, target-rank 1 scalarization, scalable transpose writes, vector print lowering, and out-of-bounds behavior. Build failures are likely to surface through missing dialect link dependencies, stale generated pass declarations, or changes to Vector transfer op APIs.
