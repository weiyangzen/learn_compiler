# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/TransformOps/BufferizationTransformOps.cpp

## Purpose
Implements transform dialect operations that invoke bufferization analyses and rewrites from transform scripts.

## Important APIs/data structures
Important ops are `BufferLoopHoistingOp`, `OneShotBufferizeOp`, `EliminateEmptyTensorsOp`, and `EmptyTensorToAllocTensorOp`. The file defines `BufferizationTransformDialectExtension` and `registerTransformDialectExtension`.

## Control Flow
`BufferLoopHoistingOp` applies `hoistBuffersFromLoops` to each target and declares handle-read/payload-modify effects. `OneShotBufferizeOp` verifies option combinations, builds `OneShotBufferizationOptions`, configures memcopy as either `memref.copy` or `linalg.copy`, then runs module or operation one-shot bufferization depending on function-boundary settings. `EliminateEmptyTensorsOp` runs empty tensor elimination on payload targets. `EmptyTensorToAllocTensorOp` replaces `tensor.empty` with `bufferization.alloc_tensor` and returns the created op handle. The extension declares generated Bufferization and MemRef dialects and registers generated transform ops.

## Dependencies
Uses Bufferization IR/transforms, OneShotAnalysis, OneShotModuleBufferize, Linalg, MemRef, Tensor, Transform dialect, side-effect interfaces, parser support, and generated transform op classes/enums.

## Integration Points
Provides the transform dialect extension entry point for bufferization. Transform scripts use these ops to call bufferization pipelines as part of structured transform workflows.

## Risks
`OneShotBufferizeOp` requires module targets when function-boundary bufferization is enabled. Diagnostic failures are silenceable and must be propagated carefully. Memcpy option strings are restricted to two values.

## Test/build signals
Build depends on `MLIRBufferizationTransformOpsIncGen`. Tests should parse transform IR, verify option validation, check transform effects, and run payload transformations for bufferization, loop hoisting, empty tensor elimination, and tensor.empty replacement.
