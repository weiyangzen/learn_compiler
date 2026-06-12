# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/FuncBufferizableOpInterfaceImpl.cpp

## Purpose
This file provides external `BufferizableOpInterface` models for the Func dialect, enabling one-shot/module bufferization to reason about `func.func`, `func.call`, and `func.return`. It bridges tensor function signatures and buffer-like ABI forms.

## Important APIs/data structures
The exported helpers are `bufferization::getReturnOps(func::FuncOp)` and `func_ext::registerBufferizableOpInterfaceExternalModels`. Important local helpers include `getBufferizedFunctionArgType`, `getCalledFunction`, `getFuncAnalysisState`, `getFuncOpAnalysisState`, and `getEquivalentFuncArgIdx`.

The key interface models are `CallOpInterface`, `ReturnOpInterface`, and `FuncOpInterface`. They consume `FuncAnalysisState`, `FuncOpAnalysisState`, aliasing return-value maps, equivalent function-argument maps, and read/write argument sets.

## Control Flow
`CallOpInterface` queries callee analysis to determine reads, writes, and aliasing results. When bufferizing calls, it computes result buffer types, converts tensor operands to buffers, adapts operand types with casts or reallocations, creates a new `func.call`, copies attributes, and replaces the old op.

`FuncOpInterface` detects tensor semantics in function signatures and block arguments, computes bufferized argument/result types, bufferizes block signatures, converts tensor return operands with `bufferization.to_buffer`, and updates the function type. External functions are handled by signature rewrite only. `ReturnOpInterface` reports reads but leaves actual return rewriting to function bufferization.

## Dependencies
The file depends on BufferizableOpInterface, Bufferization dialect/type conversion hooks, unstructured-control-flow bufferization support, One-Shot analysis, Func dialect, and symbol table lookup.

## Integration Points
These models are registered as Func dialect extensions and are required by `OneShotModuleBufferize.cpp` when `bufferizeFunctionBoundaries` is enabled. They connect function-boundary analysis results to ordinary op bufferization.

## Risks
The code is conservative when callee analysis is unavailable, assuming reads/writes and unknown aliases. Recursive call cycles may therefore produce more copies. The local source contains a duplicated `FunctionType funcType = funcOp.getFunctionType();` line in `CallOpInterface::getBufferType`, which is a build-risk signal if present in the active source. Layout conversion is also conservative and may insert casts/reallocations.

## Test/build signals
Tests should cover external functions, private/public callees, call cycles, argument layout attributes, return type conversion, alias/equivalence propagation, read/write argument annotations, and call-site operand type mismatches.
