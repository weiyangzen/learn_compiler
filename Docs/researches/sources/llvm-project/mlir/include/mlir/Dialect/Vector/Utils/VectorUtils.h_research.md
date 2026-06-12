# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Utils/VectorUtils.h

## Purpose
This header declares utility functions and templates shared by Vector dialect transformations. It covers dimension handling, transfer/mask construction, contiguous slice checks, unroll helpers, linearization predicates, permutation map construction, and rewrite support for maskable operations.

## Important APIs/Data Structures
Key APIs include `createOrFoldDimOp`, `isTranspose2DSlice`, `isContiguousSlice`, `createUnrollIterator`, `getMixedSizesXfer`, `isLinearizableVector`, `createReadOrMaskedRead`, `createWriteOrMaskedWrite`, `isValidMaskedInputVector`, `unrollVectorOp`, `unrollVectorValue`, and `makePermutationMap`. `MaskableOpRewritePattern<SourceOp>` is an inline template wrapper around `OpRewritePattern` that redirects insertion outside `vector.mask` regions and replaces either the source op or its masking op. `makeVscaleConstantBuilder` returns a closure that lazily creates one `vector.vscale` and multiplies it by constants.

## Control Flow
Most functions are declarations, but `MaskableOpRewritePattern` defines important rewrite control flow. It checks `MaskableOpInterface`, detects whether the operation is masked, adjusts the insertion point to the masking op if needed, calls the subclass hook `matchAndRewriteMaskableOp`, and then erases or replaces the correct root operation. Utility builders create transfer reads/writes with masks or in-bounds attributes depending on shape compatibility.

## Dependencies
The header depends on Arith, MemRef, Tensor, UB, Vector IR, indexing utilities, built-in attributes, LLVM support, `DenseMap`, and `TypeSwitch`. It forward declares Affine, operation, type, block, builder, and transfer interfaces. `makePermutationMap` depends on affine loop-to-vector-dimension metadata through `DenseMap<Operation *, unsigned>`.

## Integration Points
Vector lowering, vectorization, transfer splitting, mask materialization, and linearization passes use these helpers to avoid duplicating shape, mask, and rewrite mechanics. The matcher namespace provides `operatesOnSuperVectorsOf` for transformation filters that should only touch super-vector operations.

## Risks
Maskable rewrites must return the replacement value for the correct root op, especially when the source op is wrapped by `vector.mask`. Contiguous-slice and permutation-map utilities encode assumptions about layouts, loop invariance, and vectorization legality. Incorrect shape/mask validation can produce out-of-bounds transfers or invalid vector IR.

## Test/Build Signals
Build requires all declared utilities to be defined and the inline template to compile for concrete pattern subclasses. Tests should cover masked and unmasked rewrite paths, transfer read/write creation for memref and tensor semantics, scalable-vector unroll rejection, permutation map examples, linearization predicates, and contiguous memref slice detection.
