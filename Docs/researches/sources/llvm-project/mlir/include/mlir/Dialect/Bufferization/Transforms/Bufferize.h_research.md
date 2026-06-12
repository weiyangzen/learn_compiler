# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/Bufferize.h

## Purpose
Declares the core bufferization driver APIs for converting tensor IR to memref/buffer IR.

## Important APIs/Data Structures
`BufferizationStatistics`, `bufferizeOp`, and `bufferizeBlockSignature` are the main declarations.

## Control Flow
`bufferizeOp` rewrites operations implementing `BufferizableOpInterface` using configured options and state. `bufferizeBlockSignature` changes tensor block arguments to buffers and wraps caller operands/results at branch boundaries.

## Dependencies
It depends on MLIR dialect conversion support and Bufferization interface types provided by other headers.

## Integration Points
Called by one-shot bufferization and custom bufferization pipelines after analysis has determined safe in-place/out-of-place behavior.

## Risks
`bufferizeOp` does not itself resolve read-after-write conflicts; callers must use one-shot analysis or force copy-before-write when needed. Branch callers must implement `BranchOpInterface` for block signature rewriting.

## Test/Build Signals
End-to-end bufferization tests, pass statistics for allocations/deallocations/in-place counts, and block argument bufferization tests validate it.
