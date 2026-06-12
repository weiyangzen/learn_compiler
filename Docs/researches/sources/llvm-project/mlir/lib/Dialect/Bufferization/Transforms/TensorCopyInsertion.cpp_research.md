# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/TensorCopyInsertion.cpp

## Purpose
This file inserts explicit tensor-level copies to resolve one-shot bufferization conflicts. It runs analysis first, then asks each bufferizable operation to materialize conflict-resolution copies, usually via `bufferization.alloc_tensor`.

## Important APIs/data structures
The two overloads of `mlir::bufferization::insertTensorCopies` are the public entry points. One overload builds a `OneShotAnalysisState` and runs either module or op analysis. The second overload consumes an existing `AnalysisState` and `BufferizationState`.

The key interface hook is `BufferizableOpInterface::resolveConflicts`.

## Control Flow
The option-based overload creates analysis state, runs `analyzeModuleOp` when function-boundary bufferization is enabled or `analyzeOp` otherwise, exits early for `testAnalysisOnly`, and delegates to the state-based overload. The state-based overload walks nested operations, skips nested symbol-table scopes when the root is itself a symbol table, dynamically casts each op to a bufferizable op through options, and calls `resolveConflicts` with an insertion point at that op. Any failure interrupts the walk.

## Dependencies
It depends on BufferizableOpInterface, Bufferize utilities, One-Shot analysis, One-Shot module bufferization, and shared bufferization transform declarations.

## Integration Points
This is phase two of One-Shot Bufferize: after analysis but before actual bufferization. `OneShotAnalysis.cpp` and `OneShotModuleBufferize.cpp` call it unless copy-before-write mode bypasses analysis.

## Risks
The walk currently visits regions of disallowed or non-bufferizable ops except across symbol-table boundaries, and comments indicate existing tests rely on that behavior. Correctness depends heavily on each op's `resolveConflicts` implementation matching its analysis semantics.

## Test/build signals
Tests should cover op-level and module-level analysis modes, `testAnalysisOnly`, nested symbol table skipping, conflict insertion around nested ops, failure propagation from `resolveConflicts`, and interaction with `copyBeforeWrite` pipelines.
