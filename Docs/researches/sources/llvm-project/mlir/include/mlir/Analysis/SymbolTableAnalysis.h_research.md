# Research: sources/llvm-project/mlir/include/mlir/Analysis/SymbolTableAnalysis.h

## Purpose
This header declares a pass analysis that caches symbol tables across MLIR passes. It wraps a `SymbolTableCollection` and keeps a reference to the top-level operation's symbol table.

## Important APIs/Data Structures
`SymbolTableAnalysis` constructs from a top-level `Operation *` and immediately obtains the top-level `SymbolTable` from its `SymbolTableCollection`.

`getSymbolTables` returns the mutable collection for nested symbol table lookup and updates. `getTopLevelSymbolTable` returns the top-level table. `getTopLevelOp<OpT>` casts the top-level symbol table operation to a requested operation type. `isInvalidated` always returns false, relying on passes to keep tables up to date.

Private state consists of `SymbolTableCollection symbolTables` and `SymbolTable &topLevelSymbolTable`.

## Control Flow
Analysis construction initializes the cache for the top operation. Passes request the analysis from the analysis manager and then use the collection or top-level table for symbol operations. The invalidation hook ignores preserved-analysis state and keeps the analysis alive across passes.

## Dependencies
The header includes `mlir/IR/SymbolTable.h` and `mlir/Pass/AnalysisManager.h`. It uses MLIR `Operation`, `SymbolTableCollection`, `SymbolTable`, `AnalysisManager::PreservedAnalyses`, and `cast`.

## Integration Points
This analysis is intended for pass pipelines that repeatedly query or mutate symbol tables. It integrates with MLIR's pass analysis manager and with symbol-table-aware passes that use `SymbolTable::insert` and `SymbolTable::erase` or corresponding collection APIs to maintain cache consistency.

## Risks
The analysis declares itself never invalidated, so correctness depends on pass discipline. Direct IR mutations that add, erase, rename, or move symbol-table operations without updating the collection can stale the cache. `getTopLevelOp<OpT>` assumes the top-level operation has the requested type and will assert or fail if used incorrectly.

## Test/Build Signals
Tests should check analysis construction for symbol-table operations, repeated queries across passes, nested symbol lookup through the collection, preservation across analysis-manager invalidation points, and correct cache behavior when passes mutate symbols through supported APIs.
