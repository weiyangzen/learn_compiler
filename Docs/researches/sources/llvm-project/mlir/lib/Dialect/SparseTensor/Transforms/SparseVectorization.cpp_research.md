# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseVectorization.cpp

## Purpose

`SparseVectorization.cpp` vectorizes restricted `scf.for` loops emitted by the sparse tensor loop emitter. It transforms unit-stride, sparsifier-marked scalar loops into vector loops using MLIR vector operations, including masked loads/stores, gather/scatter, vector masks, vector reductions, and optional scalable-vector support.

## Important APIs/data structures

- `populateSparseVectorizationPatterns(...)` is the public entry point and registers vector-step lowering, `ForOpRewriter`, and reduction-chain cleanup patterns.
- `VL` stores the target vectorization configuration: vector length, scalable-vector enablement, and 32-bit SIMD index enablement.
- Helper builders include `vectorType`, `genVectorMask`, `genVectorInvariantValue`, `genVectorLoad`, `genVectorStore`, and `genVectorReducInit`.
- Analysis/codegen helpers `vectorizeSubscripts`, `vectorizeExpr`, and `vectorizeStmt` are deliberately called twice: first in analysis mode, then in codegen mode once success is known.
- Cleanup patterns `ReducChainBroadcastRewriter` and `ReducChainInsertRewriter` remove scalar-reduction-to-vector-reduction chains that would otherwise block further vectorization.

## Control Flow

`ForOpRewriter` only accepts `scf.for` loops with one block, step one, and the `LoopEmitter` sparse loop marker attribute. `vectorizeStmt` then recognizes two loop shapes:

- Reduction loops terminated by a non-empty `scf.yield`. The rewriter creates a new vector-typed `scf.for`, initializes a vector reduction value, vectorizes the reduction expression, masks inactive lanes, emits vector yield, then horizontally reduces the vector result.
- Store loops whose last non-terminator operation is `memref.store`. The rewriter changes the loop step to vector length, vectorizes the store subscripts and RHS expression, then replaces the scalar store with masked store or scatter.

Expression vectorization supports loop induction values, invariants, memref loads, a curated set of arith/math unary and binary operations, and shift operations with invariant shift factors. Subscript vectorization supports direct innermost induction indices, invariant outer indices, indirect innermost loads for gather/scatter, and simple invariant-base-plus-index address expressions.

## Dependencies

The file depends on sparse codegen utilities, `LoopEmitter` for the marker attribute name, affine min for mask construction, arith/math/memref/SCF/vector dialects, vector lowering patterns, and matcher utilities. It relies on `vector::GatherOp`, `vector::ScatterOp`, `vector::MaskedLoadOp`, `vector::MaskedStoreOp`, `vector::CreateMaskOp`, `vector::StepOp`, `vector::VectorScaleOp`, and `vector::ReductionOp`.

## Integration Points

- Called from `SparseVectorizationPass` in `SparseTensorPasses.cpp` after sparse loops have been generated and marked by `LoopEmitter`.
- The pass also registers vector-to-vector canonicalization patterns, allowing all-true masks and cleanup rewrites to simplify generated vector IR.
- It is not a general vectorizer; it is tailored to sparsifier output and should run where loop bodies still match the simple forms emitted by sparse lowering.

## Risks

- The accepted loop form is intentionally narrow. Extra operations, multiple yields, non-unit stride, missing loop marker attributes, or unsupported expressions prevent vectorization.
- Indirect gather/scatter indexing has subtle width behavior; `enableSIMDIndex32` trades performance against address-range assumptions for 32-bit coordinates.
- 64-bit index vectors have a noted signed-addressing concern in LLVM-style addressing.
- Reduction rewrites temporarily replace uses in ways the comments describe as not fully type safe, relying on immediate cleanup of obsolete scalar loops.
- Mask generation depends on later loop/vector optimizations to simplify all-true or cleanup-lane cases.

## Test/build signals

Tests should cover marked sparse loops for vectorized stores, indirect gather/scatter, invariant broadcasts, induction-vector generation, supported unary/binary operations, reductions for add/mul/and/or/xor-like cases, scalable-vector stepping, 32-bit index mode, and cleanup of reduction broadcast/insert chains. Negative tests should confirm unsupported loop bodies remain unchanged. Build signals include successful compilation against current vector dialect APIs and pass tests using nonzero vector length, since `SparseVectorizationPass` rejects zero length before pattern application.
