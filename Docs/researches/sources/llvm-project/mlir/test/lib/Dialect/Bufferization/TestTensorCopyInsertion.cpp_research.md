# Research: sources/llvm-project/mlir/test/lib/Dialect/Bufferization/TestTensorCopyInsertion.cpp

## Purpose
Defines a test pass for tensor copy insertion after one-shot bufferization analysis. It validates how conflicts and function-boundary settings affect inserted tensor copies.

## Important APIs/Data Structures
- Options include `allow-return-allocs-from-loops`, `bufferize-function-boundaries`, and `must-infer-memory-space`.
- Uses one-shot analysis and bufferization transform helpers.
- `TestTensorCopyInsertionPass` is an operation pass.

## Control Flow
The pass configures analysis/bufferization options from command-line flags, runs tensor copy insertion over the operation, and reports failure through pass infrastructure when analysis cannot proceed.

## Dependencies
- Bufferization IR, OneShotAnalysis, Bufferization transforms, Pass support, and LLVM command-line options.

## Integration Points
- Registered by `registerTestTensorCopyInsertionPass()`.
- Shares the Bufferization test library with one-shot module bufferization tests.

## Risks
- Memory-space inference and function-boundary options materially change expected IR.
- Copy insertion correctness depends on alias/conflict analysis, which can change as bufferization evolves.

## Test/Build Signals
Test signal is inserted tensor-copy operations or diagnostics under specific option combinations.
