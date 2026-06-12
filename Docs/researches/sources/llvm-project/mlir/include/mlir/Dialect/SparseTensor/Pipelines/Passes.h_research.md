# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/Pipelines/Passes.h

## Purpose
This header declares the public sparse tensor pipeline entry points and the option bundle for the standard `sparsifier` pipeline. The pipeline lowers sparsity-agnostic MLIR that uses sparse tensor types into concrete sparse tensor algorithms and ultimately LLVM-oriented IR.

## Important APIs and Data Structures
`SparsifierOptions` derives from `PassPipelineOptions<SparsifierOptions>` and collects pipeline-level options. It includes sparsification options such as sparse parallelization strategy, sparse emit strategy, runtime-library enablement, bufferization analysis mode, buffer initialization, sparse deallocation behavior, vector length, vector-to-LLVM lowering options, GPU target triple/chip/features/format, GPU library generation, and GPU thread count.

`sparsificationOptions()` projects the pipeline options into `SparsificationOptions`. `convertVectorToLLVMOptions()` projects vector lowering flags into `ConvertVectorToLLVMPassOptions`.

The exported functions are `buildSparsifier(OpPassManager &, const SparsifierOptions &)` and `registerSparseTensorPipelines()`.

## Control Flow
Clients construct or parse `SparsifierOptions`, call `buildSparsifier`, and receive a sequence of passes assembled into an `OpPassManager`. The options are partially projected into individual pass option structs. Registration exposes the pipeline to MLIR pass pipeline parsing.

## Dependencies
The file includes `ConvertVectorToLLVMPass.h`, sparse tensor transform pass declarations, and pass option support. It uses option parsing utilities from `mlir::detail` and `llvm::cl`, along with enums declared in `Transforms/Passes.h`.

## Integration Points
This is the high-level integration surface for tools that want the full sparse tensor lowering pipeline rather than manually building individual passes. It must remain synchronized with TableGen pass options in `Transforms/Passes.td`, especially for sparsification and vector lowering flags.

## Risks
Several options are duplicated with pass TableGen definitions, and comments call out synchronization risk. Mismatched default values or enum names would make command-line pipeline behavior diverge from individual pass behavior. GPU format comments also document runtime compatibility tradeoffs for PTX/CUBIN/fatbin generation.

## Test and Build Signals
Useful signals are successful compilation of pipeline registration and tests that parse the `sparsifier` pipeline with each option. End-to-end sparse tensor lowering tests should cover runtime-library mode, direct codegen mode, vectorization, bufferization-analysis-only mode, and GPU-related options where available.
