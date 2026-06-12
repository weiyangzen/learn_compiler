# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/OneShotModuleBufferize.h

## Purpose
Declares module-level one-shot bufferization entry points for whole-module and operation-scoped bufferization.

## Important APIs/Data Structures
`analyzeModuleOp`, `bufferizeModuleOp`, `removeBufferizationAttributesInModule`, and `runOneShotModuleBufferize` are the public declarations. They operate on any `SymbolTable` operation and accept `OneShotAnalysisState`, `OneShotBufferizationOptions`, `BufferizationState`, and optional `BufferizationStatistics` as appropriate.

## Control Flow
Callers can analyze a symbol-table op first, bufferize nested ops without rerunning analysis, remove temporary function-argument attributes, or run the full one-shot module bufferization flow that analyzes call relationships and bufferizes functions one by one.

## Dependencies
It depends on forward-declared MLIR operations, one-shot analysis state/options, bufferization state/statistics, and `llvm::LogicalResult`.

## Integration Points
Used by the one-shot bufferize pass and transform dialect op to run complete analysis-enabled bufferization.

## Risks
Whole-module bufferization is sensitive to function boundary options, layout map inference, unknown ops, and analysis state invalidation after rewrites. `bufferizeModuleOp` does not run analysis and relies on either existing decisions, copy-before-write, or no-analysis function filtering.

## Test/Build Signals
End-to-end `one-shot-bufferize` tests, module/function boundary tests, and transform op tests exercising module bufferization validate it.
