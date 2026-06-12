# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Pipelines/Passes.h

## Purpose
Declares Bufferization pipeline registration and the standard buffer deallocation pipeline builder.

## Important APIs/Data Structures
`BufferDeallocationPipelineOptions` exposes `private-function-dynamic-ownership` and converts to `DeallocationOptions`. `buildBufferDeallocationPipeline` and `registerBufferizationPipelines` are the public functions.

## Control Flow
Clients create an `OpPassManager`, optionally configure pipeline options, call the builder to append the deallocation pipeline, and register pipeline names for command-line use.

## Dependencies
It depends on Bufferization deallocation options and MLIR pass pipeline option support.

## Integration Points
Used by MLIR tools and downstream pipelines after one-shot bufferization to insert and simplify deallocations.

## Risks
The option changes function ABI behavior for private functions, so pipeline users must understand ownership result propagation. Pipeline composition order matters relative to bufferization and canonicalization passes.

## Test/Build Signals
Pipeline registration in MLIR tools and tests invoking `buffer-deallocation-pipeline` with/without dynamic ownership validate it.
