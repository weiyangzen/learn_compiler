# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/TransformOps/BufferizationTransformOps.td

## Purpose
Defines transform dialect operations that drive Bufferization analyses and rewrites.

## Important APIs/Data Structures
Ops include `BufferLoopHoistingOp`, `OneShotBufferizeOp`, `EliminateEmptyTensorsOp`, and `EmptyTensorToAllocTensorOp`, plus transform concrete op type handles for `tensor.empty` and `bufferization.alloc_tensor`.

## Control Flow
A transform script targets payload operations or handles, then these ops run bufferization passes/patterns with attributes mirroring Bufferization options such as layout map, memory space, test analysis, and conflict printing.

## Dependencies
It includes Bufferization enums, transform dialect/types/interfaces, side-effect interfaces, and op base definitions.

## Integration Points
Provides scriptable access to one-shot bufferization and related cleanup patterns through the transform dialect.

## Risks
Transform op attributes must stay synchronized with `OneShotBufferizationOptions`; otherwise transform scripts can configure behavior that pass pipelines cannot or vice versa. Transform side effects must accurately model payload mutation.

## Test/Build Signals
Generated transform op includes/docs and transform dialect tests that run one-shot bufferization and empty-tensor elimination validate it.
