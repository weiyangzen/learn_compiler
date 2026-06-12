# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/BufferizableOpInterface.h

## Purpose
Declares the main BufferizableOpInterface support API: alias modeling, bufferization options, analysis state, bufferization state, and helper functions.

## Important APIs/Data Structures
Important types include `BufferRelation`, `AliasingOpOperand`, `AliasingValue`, `AliasList`, `OpFilter`, `BufferizationOptions`, `TraversalConfig`, `AnalysisState`, and `BufferizationState`. Helpers include `allocateTensorForShapedValue`, `getBuffer`, `getBufferType`, `hasTensorSemantics`, `replaceOpWithBufferizedValues`, `getMemRefType`, and repetitive/parallel-region queries.

## Control Flow
Bufferization configures `BufferizationOptions`, analyzes aliasing and in-place decisions through `AnalysisState`, then rewrites tensor IR to buffer IR using `BufferizationState` and op-specific generated interface hooks.

## Dependencies
It depends on MLIR operations, pattern matching, generated enums and type interfaces, symbol tables, memref/tensor types, and LLVM containers.

## Integration Points
This is the central contract implemented by tensor-semantics ops across dialects and consumed by one-shot bufferization, block signature bufferization, and custom bufferization pipelines.

## Risks
Alias/equivalence modeling is correctness-critical; wrong `BufferRelation` or read/write answers can produce memory corruption. `OpFilter` and `allowUnknownOps` change boundary insertion behavior and can mask unsupported ops.

## Test/Build Signals
Build signals are generated `BufferizableOpInterface.h.inc` and successful compilation of dialect external models. Test signals include in-place/out-of-place decisions, RaW conflict handling, unknown-op boundary insertion, and buffer type inference.
