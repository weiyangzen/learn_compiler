# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Transforms/Passes.td

## Purpose
This TableGen file defines SparseTensor transform passes, their command-line names, summaries, descriptions, constructors, dependent dialects, and options. It is the source for generated pass declarations, C API fragments, and documentation.

## Important APIs and Data Structures
Defined passes include `SparseAssembler`, `SparseReinterpretMap`, `PreSparsificationRewrite`, `SparsificationPass`, `StageSparseOperations`, `LowerSparseOpsToForeach`, `LowerForeachToSCF`, `SparseTensorConversionPass`, `SparseTensorCodegen`, `SparseBufferRewrite`, `SparseVectorization`, `SparseGPUCodegen`, `StorageSpecifierToLLVM`, `SparsificationAndBufferization`, `SparseSpaceCollapse`, and `LowerSparseIterationToSCF`.

Options include direct sparse output buffers, reinterpret map scope, loop ordering strategy, sparse parallelization strategy, sparse emit strategy, runtime-library enablement, convert rewriting enablement, buffer initialization, sparse dealloc generation, vector length and VLA/SIMD-index options, GPU thread count, and GPU library generation.

## Control Flow
The pass definitions describe the intended lowering stages. Sparse assembler wraps public ABI boundaries with assemble/disassemble operations. Reinterpret map rewrites sparse tensor mappings to level-space. Sparsification converts linalg tensor notation into explicit sparse iteration. Staging decomposes complex operations into intermediate forms. Lowering passes convert sparse ops to foreach/SCF or runtime calls/direct buffers. Later passes rewrite buffers, vectorize loops, generate GPU code, and lower storage specifier metadata to LLVM structures.

## Dependencies
This file includes `mlir/Pass/PassBase.td` and references many dependent dialects: affine, arith, bufferization, GPU, LLVM, linalg, memref, SCF, sparse_tensor, tensor, and vector. It also references enum types declared in `Transforms/Passes.h`.

## Integration Points
Generated output is included by `Transforms/Passes.h` and used by pass registration. The command-line pass names are external integration points for `mlir-opt` and textual pass pipelines. Documentation generated from this file is the user-facing SparseTensor pass reference.

## Risks
The file duplicates some enum option definitions with `Passes.h` and pipeline options, so drift can create inconsistent command-line behavior. Some passes are described as experimental or unstable, notably sparse iterator emission and sparse space collapse/lower sparse iteration. Dependent dialect lists must stay complete or passes may fail when run in tools with lazy dialect loading.

## Test and Build Signals
Clean TableGen generation of pass declarations, C API fragments, and docs is the primary build signal. Pass pipeline parser tests should cover every pass name and option. Lowering tests should verify each pass’s advertised before/after behavior, especially runtime conversion vs direct codegen and sparse iterator lowering.
