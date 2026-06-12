# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/OptUtils.h

## Purpose

`OptUtils.h` declares a helper that builds LLVM IR optimization transformers for MLIR's execution engine.

## Important APIs and Data Structures

The public API is `makeOptimizingTransformer(unsigned optLevel, unsigned sizeLevel, llvm::TargetMachine *targetMachine)`, returning `std::function<llvm::Error(llvm::Module *)>`.

## Control Flow

Execution-engine configuration can pass the returned transformer into `ExecutionEngineOptions`. During JIT compilation, the engine invokes the transformer on the LLVM module to run optimization passes corresponding to speed and size levels.

## Dependencies

It forward-declares `llvm::Module`, `llvm::Error`, and `llvm::TargetMachine`, and depends on standard `functional` and `string` headers.

## Integration Points

This utility connects command-line optimization settings or runner defaults to the LLVM pass pipeline used by `ExecutionEngine`.

## Risks

The target machine must outlive the returned transformer when supplied. Optimization levels must map correctly to LLVM pipeline behavior, and errors must be propagated to avoid executing partially transformed modules.

## Test/Build Signals

Signals include compilation of execution-engine users, tests that optimized transformers run at expected levels, target-specific optimization tests, and error propagation tests for invalid LLVM modules.
