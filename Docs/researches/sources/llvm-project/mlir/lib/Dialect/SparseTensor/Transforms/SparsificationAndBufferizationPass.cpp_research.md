# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparsificationAndBufferizationPass.cpp

## Purpose
This file implements the combined sparse tensor sparsification and bufferization pass. It runs one-shot bufferization analysis once, then lowers sparse tensor operations through the sparse pipeline while separately bufferizing remaining dense tensor operations.

## Important APIs/data structures
The file defines `SparsificationAndBufferizationPass`, `containsSparseTensor`, `runDenseBufferization`, `mlir::getBufferizationOptionsForSparsification`, and two `createSparsificationAndBufferizationPass` overloads.

Important state includes `bufferization::OneShotBufferizationOptions`, `SparsificationOptions`, pass options for sparse deallocation, runtime-library lowering, buffer initialization, vectorization width/VLA/SIMD-index settings, GPU libgen, `SparseEmitStrategy`, and `SparseParallelizationStrategy`.

## Control Flow
`runOnOperation` copies visible pass options into `SparsificationOptions`, runs a preparation pipeline containing pre-sparsification rewrites and empty-tensor-to-alloc-tensor conversion, then calls `bufferization::insertTensorCopies` to materialize one-shot analysis decisions. If analysis-only mode is enabled, it stops after annotating analysis results.

The sparse lowering pipeline optionally runs sparse GPU codegen, reinterprets maps, sparsifies generic ops, optionally lowers sparse iterator constructs through sparse-space collapse and sparse-iteration-to-SCF, stages sparse operations, lowers sparse ops to foreach and then SCF, performs LICM, optionally vectorizes, and finally chooses runtime-library conversion or direct sparse tensor codegen plus buffer rewriting. After sparse lowering, `runDenseBufferization` bufferizes remaining non-sparse operations with an op filter that denies sparse operands/results and sparse function boundaries.

## Dependencies
The file depends on SparseTensor pass declarations and many MLIR dialect/pass headers: affine, bufferization, func, GPU, LLVM, linalg, SCF, sparse tensor, vector, pass manager, and generic transforms. It relies on one-shot bufferization APIs and the sparse transform pass family declared in `Passes.h`.

## Integration Points
This pass is an aggregate pipeline entry point for clients that want sparse lowering and bufferization coordinated under one analysis. It integrates sparse-specific passes with one-shot bufferization and exposes factory functions used by pass registration or custom pipelines. Its dense bufferization filter is the boundary between sparse lowering and normal `BufferizableOpInterface` lowering.

## Risks
The pass assumes no major tensor use-def structure changes after `insertTensorCopies`; sparse subpipelines must only perform localized rewrites compatible with the analysis result. The sparse and dense paths can diverge if the op filter misses sparse function types or operands. Runtime-library and direct-codegen modes require different later passes and deallocation behavior. Option overrides must stay synchronized with pass option definitions and `SparsificationOptions`.

## Test/build signals
Build signals include generated pass base availability and successful linking against bufferization and sparse transform libraries. Tests should cover analysis-only mode, dense-only and sparse+dense modules, sparse iterator strategy, runtime-library versus direct-codegen lowering, vectorization/GPU options, and function-boundary bufferization for sparse and dense tensors.
