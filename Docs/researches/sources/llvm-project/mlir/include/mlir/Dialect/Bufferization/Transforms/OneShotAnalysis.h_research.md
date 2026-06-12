# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/OneShotAnalysis.h

## Purpose
Declares one-shot bufferization analysis options and state for deciding in-place versus out-of-place tensor bufferization.

## Important APIs/Data Structures
`OneShotBufferizationOptions`, `AnalysisHeuristic`, `OneShotAnalysisState`, alias/equivalence operations, undefined tensor tracking, cached definition/conflict queries, and extension support are the important APIs.

## Control Flow
One-shot analysis traverses operations according to a heuristic, builds alias/equivalence sets, marks operands in-place or out-of-place, caches conflict checks, and exposes the decisions to the bufferization rewrite driver.

## Dependencies
It depends on `BufferizableOpInterface`, dominance information, LLVM equivalence classes, TypeID extension machinery, and string filters.

## Integration Points
Used by the one-shot bufferize pass and transform op to perform analysis before calling the bufferization driver.

## Risks
IR mutation invalidates analysis state except for carefully analyzed new operations. The fuzzer heuristic is intended only for test-analysis mode. Extension TypeIDs must be unique.

## Test/Build Signals
Tests for RaW conflict detection, alias set dumping, heuristic variations, function filters, and pass statistics for in-place/out-of-place counts validate it.
