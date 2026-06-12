# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Sparsification.cpp

## Purpose
This file implements the core sparsification rewrite from sorted, demapped `linalg.generic` tensor kernels to explicit sparse-aware loop code. It analyzes sparse encodings and affine indexing maps, builds a tensor expression through `Merger`, emits co-iteration loop nests through `LoopEmitter`, handles sparse output insertion or expansion, and replaces the original generic op with a materialized dense or sparse result.

## Important APIs/data structures
The exported API is `mlir::populateSparsificationPatterns`, which installs `GenericOpSparsifier`.

Important local helpers include affine analysis (`isInvariantAffine`, `findAffine`, `findDepIdxSet`, `getNumNonTrivialIdxExpOnSparseLvls`, `findSparseAnnotations`), buffer setup (`genBuffers`), expression/load/store synthesis (`genTensorLoad`, `genTensorStore`, `genExp`, `relinkBranch`), loop generation (`genStmt`, `startLoopSeq`, `startLoop`, `endLoop`, `genIf`, `finalizeWhileOp`), and result materialization (`genResult`).

The main data structures are `CodegenEnv`, `Merger` tensor expressions, `LatSetId`/`LatPointId` iteration lattices, `TensorLevel` pairs from `LoopEmitter`, sparse output insertion chains, expansion buffers from `ExpandOp`, and scalarized reduction state.

## Control Flow
`GenericOpSparsifier::matchAndRewrite` first accepts only single-output, pure tensor `linalg.generic` ops with a `sorted` marker and no non-identity operands/results. It rejects sparse outputs with nontrivial affine indices, finds sparse annotations, validates reduction operators, and asks `CodegenEnv` to build and validate the tensor expression.

Emission starts by initializing `LoopEmitter`, bufferizing tensor operands locally, locating dense constant affine addresses, and then recursively calling `genStmt`. At each loop depth, `genStmt` builds optimized iteration lattices for the current expression and loop id, starts a loop sequence, emits one or more loops depending on lattice points and emit strategy, optionally emits branch `if` conditions for co-iteration cases, recurses into inner loops, and closes loops and sequence state. At leaves, it computes the scalar expression with `genExp` and stores through dense memrefs or sparse insertion/expansion paths. `genResult` finally replaces the original op with `sparse_tensor.load` for sparse results or `bufferization.to_tensor` for dense results.

## Dependencies
The file depends directly on `Utils/CodegenEnv.h`, `CodegenUtils.h`, and `LoopEmitter.h`, plus MLIR arith, bufferization, func, linalg, memref, SCF, sparse tensor, tensor dialects, and `SparseTensor/Utils/Merger.h`. It assumes `SparseReinterpretMap` or related scheduling has already produced identity indexing maps and a sorted loop order.

## Integration Points
This is the main pattern implementation behind `createSparsificationPass` and the sparse portion of `SparsificationAndBufferizationPass`. It integrates with `LoopEmitter` for loop construction, `Merger` for expression/lattice analysis, sparse tensor IR operations such as `ExpandOp`, `CompressOp`, `LoadOp`, `ExtractValOp`, and with downstream sparse lowering passes that consume these ops. It also observes `SparsificationOptions` for emit strategy and parallelization choices.

## Risks
The rewrite is highly sensitive to preconditions: missing `sorted`, non-identity maps, unsupported reductions, repeated affine loop use, or nontrivial sparse output indexing cause failure. Slice/index-reduction support is limited mostly to affine addition and has TODOs for constants and broader multiplication. Sparse output insertion must preserve lexicographic order; expansion and reductions thread SSA state through nested loops and `if` regions, so dominance or yield mismatches are easy failure modes. Parallelization is conservative but still depends on correct detection of sparse outputs and expansion state.

## Test/build signals
Build signals are compilation of `MLIRSparseTensorTransforms` and pattern registration through `Passes.h`. Test signals should include `mlir-opt` sparsification tests for sorted generic ops, dense-to-sparse insertion, sparse reductions, custom `sparse_tensor.reduce`, select insertion, expansion/compression, nontrivial dense affine indices, sparse iterator emit strategy, and negative tests for unsupported affine/reduction/output cases.
