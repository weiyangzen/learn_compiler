# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Pipelines/SparseTensorPipelines.cpp

## Purpose

`SparseTensorPipelines.cpp` defines and registers the standard sparse tensor sparsifier pipeline. The pipeline lowers sparsity-agnostic tensor IR using sparse tensor types into lower-level IR and ultimately LLVM-compatible representations, with optional GPU code generation.

## Important APIs/data structures

- `buildSparsifier(OpPassManager &pm, const SparsifierOptions &options)` constructs the pass pipeline.
- `registerSparseTensorPipelines()` registers the named `"sparsifier"` pipeline.
- The pipeline consumes `SparsifierOptions` and calls option accessors such as `sparsificationOptions()` and `convertVectorToLLVMOptions()`.
- Pass factories include linalg generalization/fusion, sparsification and bufferization, storage specifier lowering, GPU codegen/lowering, vector/SCF/affine/math/complex conversions, and final LLVM conversion.

## Control Flow

The pipeline first canonicalizes linalg structure by generalizing named ops and fusing elementwise ops. It then runs the sparsification-and-bufferization mini-pipeline with options for analysis-only testing, sparse deallocation, runtime library use, buffer initialization, vectorization, SIMD index width, GPU libgen, emission strategy, and parallelization.

If bufferization-analysis-only mode is requested, the pipeline returns early. Otherwise it lowers storage specifiers, canonicalizes functions, optionally performs sparse GPU code generation and GPU module conversion, progressively lowers linalg/vector/SCF/affine/math/complex/memref constructs, attaches/finalizes GPU targets when requested, converts to LLVM, and reconciles unrealized casts.

## Dependencies

The file includes MLIR conversion passes, arith/bufferization/func/GPU/linalg/memref/sparse tensor transform pass headers, pass manager support, and generic transforms. Build linkage is supplied by the neighboring CMake file.

## Integration Points

`registerSparseTensorPipelines()` exposes the pipeline to MLIR tools and clients. The pipeline depends on sparse tensor transform pass constructors and on the sparse tensor dialect's lowering contracts, including storage specifier conversion and bufferizable interface behavior.

## Risks

Pass ordering is critical: storage specifier lowering must happen after sparsification/bufferization, GPU finalization must happen after GPU codegen and before final LLVM conversion, and vector lowering is intentionally repeated. The early return for bufferization analysis is test-specific and must not accidentally skip required lowering in normal use. GPU codegen is gated by `gpuTriple.hasValue()`.

## Test/build signals

Signals include successful pipeline registration, sparsifier pipeline tests from sparse tensor IR to LLVM, analysis-only tests, GPU pipeline tests when GPU options are present, and link-time validation of every pass factory referenced here.
