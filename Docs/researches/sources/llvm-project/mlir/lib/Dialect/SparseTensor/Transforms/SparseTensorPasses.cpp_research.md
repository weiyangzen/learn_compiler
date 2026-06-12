# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseTensorPasses.cpp

## Purpose

`SparseTensorPasses.cpp` defines and instantiates the SparseTensor transform passes generated from `Passes.td`. It is the orchestration layer that connects pass options to pattern population functions, sets conversion legality, invokes greedy rewrites or partial conversions, and exposes public `create...Pass` factory functions.

## Important APIs/data structures

- Generated pass base classes come from `mlir/Dialect/SparseTensor/Transforms/Passes.h.inc`.
- Public factories include `createSparseAssembler`, `createSparseReinterpretMapPass`, `createPreSparsificationRewritePass`, `createSparsificationPass`, `createStageSparseOperationsPass`, `createLowerSparseOpsToForeachPass`, `createLowerForeachToSCFPass`, `createLowerSparseIterationToSCFPass`, `createSparseTensorConversionPass`, `createSparseTensorCodegenPass`, `createSparseBufferRewritePass`, `createSparseVectorizationPass`, `createSparseGPUCodegenPass`, and `createStorageSpecifierToLLVMPass`.
- Type converters used here include `SparseIterationTypeConverter`, `SparseTensorTypeToPtrConverter`, `SparseTensorTypeToBufferConverter`, and `StorageSpecifierToLLVMTypeConverter`.
- Pattern population functions are imported from other transform files, including sparsification, rewriting, conversion, codegen, vectorization, GPU codegen, assembler, buffer rewrite, and storage specifier lowering.

## Control Flow

Most passes construct a `RewritePatternSet`, populate it, and apply it greedily to the current operation. Conversion passes instead build a `ConversionTarget`, mark illegal operations or dialects, add dynamic legality rules, populate type conversion patterns, and call `applyPartialConversion`.

Key pass flows:

- Pre-sparsification, staging, lower-to-foreach, lower-foreach-to-SCF, assembler, reinterpret-map, sparsification, sparse buffer rewrite, vectorization, and GPU codegen are greedy pattern passes.
- `LowerSparseIterationToSCFPass` marks sparse iteration ops illegal and lowers them through SCF with a structural sparse iteration converter.
- `SparseTensorConversionPass` lowers sparse tensors to opaque runtime pointers and marks the SparseTensor dialect illegal.
- `SparseTensorCodegenPass` lowers sparse tensors to visible buffer fields. It marks most sparse dialect ops illegal but explicitly keeps `SortOp`, `PushBackOp`, and storage-specifier operations legal for later lowering.
- `StorageSpecifierToLLVMPass` lowers storage specifier types/ops to LLVM-compatible IR.

## Dependencies

This file depends on MLIR dialect headers for affine, arith, bufferization, complex, func, GPU, LLVM, linalg, SCF, SparseTensor, and tensor, plus greedy rewrite and dialect conversion utilities. Its behavior depends on generated pass option fields such as `directOut`, `scope`, `loopOrderingStrategy`, `parallelization`, `sparseEmitStrategy`, `enableRuntimeLibrary`, `createSparseDeallocs`, `enableBufferInitialization`, `vectorLength`, `enableVLAVectorization`, `enableSIMDIndex32`, and `numThreads`.

## Integration Points

- This is the central bridge between command-line/pass-manager pass names and implementation files.
- It wires conversion legality to the exact representations produced by `SparseTensorConversion.cpp`, `SparseTensorCodegen.cpp`, sparse iteration lowering, and storage specifier lowering.
- It composes generic MLIR conversion helpers for func signatures, calls, returns, branches, and SCF structural type conversion with sparse-specific pattern sets.
- GPU codegen switches between library generation and direct GPU codegen depending on whether `numThreads` is zero.

## Risks

- Conversion target legality must match the operations emitted by each pattern set. Missing legal dialects or legal ops can make otherwise-correct rewrites fail partial conversion.
- `SparseTensorCodegenPass` intentionally leaves `SortOp`, `PushBackOp`, and storage-specifier ops legal; later pipeline stages must lower them.
- `SparseTensorConversionPass` marks the whole SparseTensor dialect illegal, so any unhandled sparse op becomes a pass failure.
- `SparseVectorizationPass` fails immediately if `vectorLength` is zero.
- Option forwarding is manual in constructors; pass option drift between TD definitions and C++ constructors can silently change pipeline behavior.

## Test/build signals

Build signals include successful generation and inclusion of `Passes.h.inc`, compilation of all referenced pass bases, and link resolution for every `populate...Patterns` function and public factory. Tests should exercise pass creation with default and non-default options, conversion failure behavior for illegal leftovers, legal-op exceptions in direct codegen, vectorization with invalid `vectorLength = 0`, runtime-vs-direct sparse tensor lowering, and storage specifier LLVM lowering after codegen.
