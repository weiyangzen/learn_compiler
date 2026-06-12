# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/FuncBufferizableOpInterfaceImpl.h

## Purpose
Declares registration and helpers for BufferizableOpInterface external models on function-like operations.

## Important APIs/Data Structures
`getReturnOps(func::FuncOp)`, `func_ext::FuncOpAnalysisState`, `func_ext::FuncAnalysisState`, and `func_ext::registerBufferizableOpInterfaceExternalModels(DialectRegistry &registry)` are the main declarations. `FuncAnalysisState` stores equivalent argument mappings, aliasing return values, read/written argument sets, analyzed-function state, and cached symbol tables.

## Control Flow
A dialect registry installs the func external models. During one-shot analysis, `FuncAnalysisState::startFunctionAnalysis` initializes per-function state, return ops are collected, and function signatures, calls, returns, and related boundaries are analyzed and bufferized according to `OneShotBufferizationOptions`.

## Dependencies
It depends on `BufferizableOpInterface`, `OneShotAnalysis`, func dialect ops, `DialectRegistry`, LLVM small vectors, dense maps/sets, and symbol table collections.

## Integration Points
Used when `bufferizeFunctionBoundaries` is enabled or pipelines need func dialect operations to participate in tensor-to-buffer conversion.

## Risks
Function boundary conversion changes ABI and must remain consistent across `func.func`, call sites, and returns. External/private function handling interacts with layout map options.

## Test/Build Signals
Compilation of func external models and tests for function boundary bufferization, external functions, and call/return rewriting validate it.
