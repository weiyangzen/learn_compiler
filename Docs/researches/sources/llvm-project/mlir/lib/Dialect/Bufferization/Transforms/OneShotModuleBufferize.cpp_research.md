# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/OneShotModuleBufferize.cpp

## Purpose
This file extends One-Shot Bufferize across function boundaries. It analyzes and bufferizes functions in callee-before-caller order where possible, records function argument read/write and return aliasing information, and rewrites function signatures/calls/returns through Func dialect bufferization interfaces.

## Important APIs/data structures
Public entry points are `analyzeModuleOp`, `bufferizeModuleOp`, `runOneShotModuleBufferize`, and `removeBufferizationAttributesInModule`. The main state extension is `FuncAnalysisState`, created by `getOrCreateFuncAnalysisState`. `FuncCallerMap` maps callees to call operations. The ordering helper `getFuncOpsOrderedByCalls` separates acyclic functions from recursive/cyclic leftovers.

Other important helpers are `aliasingFuncOpBBArgsAnalysis`, `funcOpBbArgReadWriteAnalysis`, `foldMemRefCasts`, `getReturnTypes`, and bufferization-attribute cleanup.

## Control Flow
Module analysis first orders functions by call dependencies. Acyclic functions are analyzed in order, then function-boundary alias/equivalence and argument access data are stored in `FuncAnalysisState`. Recursive groups are analyzed without boundary summaries. Bufferization repeats call ordering, bufferizes each function, optionally uses copy-before-write for filtered unanalyzed functions, folds return memref casts when configured, then bufferizes non-function top-level ops and removes temporary bufferization attributes.

`runOneShotModuleBufferize` optionally runs tensor copy insertion with module-aware analysis, handles no-analysis function filters by denying those ops during analysis, respects `testAnalysisOnly`, and finally calls `bufferizeModuleOp`.

## Dependencies
It depends on BufferizableOpInterface, Bufferization type interfaces, Bufferize utilities, Func bufferizable interface registration, One-Shot analysis, Transforms helpers, Func/MemRef dialects, symbol tables, and LLVM map/vector helpers.

## Integration Points
This is the module-level orchestrator used when `OneShotBufferizationOptions::bufferizeFunctionBoundaries` is enabled. It relies on `FuncBufferizableOpInterfaceImpl.cpp` for actual `func` op rewriting and on `TensorCopyInsertion.cpp` for resolving conflicts before bufferization.

## Risks
Recursive call cycles receive conservative treatment because boundary summaries are skipped. External functions require conservative read/write assumptions or explicit access attributes. The local source shows a duplicated `isRead = true;` line in the external-function path, which is semantically redundant but worth watching in build diffs.

## Test/build signals
Tests should cover acyclic and recursive call graphs, external functions, return alias/equivalence annotations, buffer access attributes, no-analysis filters, result layout inference, memref.cast folding, symbol-table nesting, and cleanup of temporary bufferization attributes.
