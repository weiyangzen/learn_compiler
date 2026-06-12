# Research: sources/llvm-project/mlir/test/lib/Dialect/Bufferization/TestOneShotModuleBufferize.cpp

## Purpose
Provides a module-level test pass for one-shot module bufferization, including function-boundary behavior and finalizing bufferization transforms.

## Important APIs/Data Structures
- `TestOneShotModuleBufferizePass` operates on `ModuleOp`.
- `runOneShotModuleBufferize` is the primary API under test.
- Uses bufferization IR, OneShotModuleBufferize, Bufferize, and transform helpers.

## Control Flow
The pass constructs one-shot bufferization options, invokes module bufferization on the whole module, and signals failure when analysis or rewriting fails. It is intentionally thin to expose the library API in tests.

## Dependencies
- Bufferization IR and transforms, Func IR, Pass support, and ModuleOp infrastructure.

## Integration Points
- Registered by `registerTestOneShotModuleBufferizePass()`.
- Built as part of `MLIRBufferizationTestPasses`.

## Risks
- Module-level bufferization can rewrite function signatures, so tests must account for cross-function effects.
- Failures may originate in analysis aliasing decisions rather than rewrite mechanics.

## Test/Build Signals
Expected signal is tensor IR converted to buffer/memref-oriented IR when the test pass runs.
