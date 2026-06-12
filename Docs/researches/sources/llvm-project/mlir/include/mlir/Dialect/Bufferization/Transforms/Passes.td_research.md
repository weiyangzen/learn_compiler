# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/Passes.td

## Purpose
Defines the TableGen pass metadata for the Bufferization transform pipeline, including pass names, command-line options, statistics, summaries, and dependent dialects.

## Important APIs/Data Structures
Pass defs include `OwnershipBasedBufferDeallocationPass`, `BufferDeallocationSimplificationPass`, `OptimizeAllocationLivenessPass`, `LowerDeallocationsPass`, `BufferHoistingPass`, `BufferLoopHoistingPass`, `BufferResultsToOutParamsPass`, `DropEquivalentBufferResultsPass`, `EmptyTensorToAllocTensorPass`, `OneShotBufferizePass`, `PromoteBuffersToStackPass`, and `EmptyTensorEliminationPass`. `layoutMapClValues` supplies the enum CLI values for bufferization layout conversion options.

## Control Flow
TableGen consumes these definitions to generate pass declaration, registration, C API, and documentation fragments. Runtime control flow is determined by the generated options structures and factories, then by the implementation files that use these option values.

## Dependencies
Depends on `mlir/Pass/PassBase.td` and names dialects such as bufferization, arith, memref, scf, func, and tensor as dependent dialects for registration.

## Integration Points
The sibling `Passes.h` includes generated declarations from this file. MLIR tools expose the pass names such as `one-shot-bufferize`, `bufferization-lower-deallocations`, and `buffer-results-to-out-params` through pass pipelines.

## Risks
Command-line spelling and default changes are externally visible. One-shot bufferization options interact in subtle ways, especially function-boundary bufferization, layout map inference, memory-space inference, and analysis-only/debug paths.

## Test/Build Signals
Build signals come from TableGen generation of pass headers and docs. Test signals include pass-pipeline parsing, option round-trips, dependent dialect loading, and lit tests for every pass listed in this file.
