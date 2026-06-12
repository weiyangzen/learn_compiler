# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/TransposeMatmul.cpp

## Purpose

`TransposeMatmul.cpp` implements target-independent rewrites that convert tensor `linalg.matmul` and `linalg.batch_matmul` operations into transposed named variants by inserting an explicit `linalg.transpose` on either the left-hand or right-hand input.

## Important APIs/data structures

- `transposeMatmul(RewriterBase &, linalg::MatmulOp, bool transposeLHS)` rewrites `linalg.matmul` to `linalg.matmul_transpose_a` or `linalg.matmul_transpose_b`.
- `transposeBatchMatmul(RewriterBase &, linalg::BatchMatmulOp, bool transposeLHS)` rewrites `linalg.batch_matmul` to `linalg.batch_matmul_transpose_a` or `linalg.batch_matmul_transpose_b`.
- `TransposeMatmul` and `TransposeBatchMatmul` are pattern wrappers for the two functional helpers.
- `populateTransposeMatmulPatterns(RewritePatternSet &, bool transposeLHS)` registers both patterns with a shared side-selection flag.
- The non-batch transpose permutation is `{1, 0}`; the batch transpose permutation is `{0, 2, 1}`.

## Control Flow

The matmul helper first rejects ops with user-defined indexing maps and ops without pure tensor semantics. It chooses the LHS or RHS input according to `transposeLHS`, gathers dynamic dimensions in the order required by the transposed result type, creates a `tensor.empty` with shape `[input_dim_1, input_dim_0]`, and emits `linalg.transpose` with permutation `[1, 0]`. It then creates either `MatmulTransposeAOp` or `MatmulTransposeBOp` with the transposed input substituted on the selected side, preserves the original output operands and result types, and replaces the original matmul.

The batch helper follows the same structure but preserves the batch dimension and swaps only the two matrix dimensions. It creates an empty tensor with shape `[batch, dim_2, dim_1]`, emits a transpose with permutation `[0, 2, 1]`, creates the selected batch-transpose named op, and replaces the original batch matmul. The rewrite patterns simply call the helpers and return pattern failure on rejected cases.

## Dependencies

The file depends on `mlir/Dialect/Linalg/Transforms/Transforms.h` for the public declarations and Linalg named op classes, and on MLIR pattern rewriting. Through those declarations and op classes, it uses tensor utilities such as `tensor::DimOp` and `tensor::EmptyOp`, shaped type inspection, Linalg `TransposeOp`, and named matmul transpose variants.

## Integration Points

The public helper functions can be used by transform dialect implementations or custom passes that want direct control over which input is transposed. `populateTransposeMatmulPatterns` integrates the transformation into pattern-based pipelines. The generated transpose and transposed matmul named ops are expected to feed later canonicalization, fusion, packing, vectorization, or backend-specific lowering.

## Risks

The rewrite only supports default matmul semantics; user-defined maps are rejected to avoid changing extended indexing behavior. It only supports tensor semantics, so buffer matmul forms are intentionally skipped. Dynamic dimension collection must match the transposed tensor shape order exactly, especially for batch matmul where the dynamic dimensions are gathered as batch, swapped-second, swapped-first. The transform can introduce an explicit transpose that may be profitable only if later passes fold, fuse, or lower it well.

## Test/build signals

Build signals include successful compilation against the named matmul transpose op classes. Test signals include rewrites for LHS and RHS transposition of `linalg.matmul`, LHS and RHS transposition of `linalg.batch_matmul`, correct `tensor.empty` dynamic dimension operands, correct transpose permutations, preservation of result types and outputs, and negative tests for user-defined maps and non-tensor semantics.
