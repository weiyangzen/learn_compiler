# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseTensorRewriting.cpp

## Purpose

`SparseTensorRewriting.cpp` implements sparse-specific canonicalization and staging rewrites before final conversion/codegen. It prepares high-level tensor, linalg, and sparse tensor operations for sparsification and later lowering by folding obvious forms, generating sparse semiring constructs, lowering sparse meta-ops to `foreach`, staging reshape/concatenate/convert/new/out operations, and finally lowering `sparse_tensor.foreach` to SCF loops.

## Important APIs/data structures

- Public pattern entry points are `populatePreSparsificationRewriting`, `populateLowerSparseOpsToForeachPatterns`, and `populateLowerForeachToSCFPatterns`.
- Helper predicates identify sparse operands, materializing tensor allocation, sampling kernels, sum-of-products reductions, and zero yields.
- `TensorLike` abstracts allocation, insertion, and finalization for sparse and dense destination tensors.
- `LoopEmitter` drives lowering of `ForeachOp` to coordinate loops.
- Sparse tensor IR operations used heavily include `ConvertOp`, `ForeachOp`, `LoadOp`, `NumberOfEntriesOp`, `UnaryOp`, `BinaryOp`, `ReduceOp`, `YieldOp`, `ReinterpretMapOp`, `CrdTranslateOp`, `ConcatenateOp`, `NewOp`, `OutOp`, and accessor ops emitted by print rewriting.

## Control Flow

Pre-sparsification patterns perform local and algebraic cleanup:

- Fold extract-slice from concat back to the matching concat input.
- Fuse sparse `convert` into a single-result linalg producer when the init materialization can be retargeted.
- Fold zero-yield linalg generics over fresh outputs.
- Fuse sparse sampling multiply over a producer sum-of-products kernel to reduce intermediate work.
- Repair sparse `tensor.cast` into `sparse_tensor.convert`.
- Rewrite sparse selects and certain reductions into sparse semiring-style `BinaryOp`, `UnaryOp`, and `ReduceOp`.
- Lower `sparse_tensor.print` into `vector.print` plus sparse accessor operations.

Lower-to-foreach patterns stage higher-level sparse ops:

- Sparse reshapes allocate a COO or target buffer, iterate source entries with `ForeachOp`, reshape coordinates, insert into the buffer, load, and optionally convert.
- Dense/sparse reshape mixes are split into dense reshape plus sparse convert.
- `tensor.dim` on sparse tensors becomes `LvlOp` for permutations or affine lvl-to-dim computation for non-permutation maps.
- `ConcatenateOp` iterates each input, offsets the concatenation dimension, and inserts nonzero values into a destination buffer.
- `DirectConvertRewriter` implements sparse/dense conversion by iterating source entries and inserting into an allocated destination, with optional zero filtering.
- `NewRewriter` rewrites non-COO-start file input through an ordered COO temporary and `ConvertOp` when runtime codegen is disabled.
- `OutRewriter` writes sparse tensors through sparse tensor writer runtime calls by iterating entries with `ForeachOp`.

Lower-foreach-to-SCF patterns translate `CrdTranslateOp` to `affine.apply` results and lower `ForeachOp` using `LoopEmitter`, with a special dense rank-0 path and a sparse constant path.

## Dependencies

The file depends on sparse codegen utilities, `LoopEmitter`, sparse storage layout/type helpers, linalg, tensor, bufferization, memref, SCF, affine, arith, vector, and matcher utilities. It also emits runtime writer calls for `OutOp` and relies on sparse tensor type encodings for coordinate translation and COO staging decisions.

## Integration Points

- `PreSparsificationRewritePass` calls `populatePreSparsificationRewriting`.
- `LowerSparseOpsToForeachPass` calls `populateLowerSparseOpsToForeachPatterns`, with options controlling whether direct convert and runtime-free `new` rewrites are enabled.
- `LowerForeachToSCFPass` calls `populateLowerForeachToSCFPatterns`.
- The staged output feeds later sparse tensor conversion/codegen passes: many rewrites intentionally create `ForeachOp`, `ConvertOp`, `LoadOp`, `AllocTensorOp`, `tensor.insert`, and `DeallocTensorOp` that downstream passes know how to lower.

## Risks

- Several rewrites rely on algebraic transformations that may alter floating-point behavior, especially multiply-over-add fusion.
- Select semiring rewriting only handles direct block-argument true/false values and dense or invariant conditions.
- Reduction semiring rewriting currently densifies certain reductions semantically rather than using a more efficient implicit-zero strategy.
- `ForeachRewriter` does not support ordered foreach on non-constant input and rejects rank-0 sparse tensors.
- Concatenate assumes static input sizes along the concatenation dimension and emits an error if staging requiring extra sort was not done.
- New/convert staging and reshape buffers rely on COO temporaries and later cleanup/deallocation patterns; missing downstream passes can leave high-level sparse ops.

## Test/build signals

Tests should cover each population entry point separately: pre-sparsification algebraic rewrites, semiring select/reduction generation, sparse print lowering, sparse-to-sparse and sparse/dense reshapes, sparse `tensor.dim`, concatenate, direct convert, runtime-disabled `new`, `out`, sparse constants, rank-0 dense foreach, and normal foreach-to-SCF loop generation. Build signals include successful compilation against `LoopEmitter` and sparse tensor IR APIs, and pipeline tests should verify that staged ops are accepted by subsequent conversion/codegen passes.
