# Research: sources/llvm-project/mlir/include/mlir/Pass/AnalysisManager.h

## Purpose
This header declares MLIR's analysis management infrastructure. It caches analyses per operation, supports nested analysis managers for child operations, tracks preservation and invalidation, and exposes hooks for pass instrumentation.

## Important APIs/Data Structures
- `detail::PreservedAnalyses` stores preserved analysis `TypeID`s and an all-analyses marker.
- `AnalysisConcept` and `AnalysisModel<AnalysisT>` type-erase cached analysis instances and invalidation logic.
- `AnalysisMap` owns analyses for one operation and lazily constructs them using constructors that accept either `OpT` or `OpT, AnalysisManager &`.
- `NestedAnalysisMap` stores an operation's `AnalysisMap`, child maps, and either parent or top-level instrumentor.
- `AnalysisManager` is a by-value wrapper over a `NestedAnalysisMap`.
- `ModuleAnalysisManager` owns the top-level nested analysis storage.

## Control Flow
Passes request analyses through `AnalysisManager::getAnalysis`, which checks the per-op cache, runs before/after analysis instrumentation around construction, and stores the result by `TypeID`. After a pass, the manager invalidates caches by asking each analysis whether it is invalidated by the preserved set. Nested requests create or reuse child `NestedAnalysisMap` instances.

## Dependencies
The header depends on core `Operation`, pass instrumentation, MLIR `TypeID`, LLVM dense maps, map vectors, pointer sets, type-name support, and optional references. It expects analyses to optionally provide `isInvalidated(const PreservedAnalyses &)`.

## Integration Points
`Pass` exposes these APIs through `getAnalysis`, `getChildAnalysis`, and cached parent/child analysis helpers. `PassManager` uses the invalidation path after pass execution. Instrumentations observe analysis computation through `PassInstrumentor`.

## Risks
Cached analyses may be stale when obtained through cached-only APIs if callers ignore invalidation semantics. Analyses with dependencies must rely on MapVector insertion order and correct preservation behavior. Nested analysis managers assume the requested child is a descendant of the current operation.

## Test/Build Signals
Tests should cover lazy construction, constructor overload selection, preservation and custom invalidation, parent/child cached analysis queries, clearing caches, and instrumentation callbacks. Build signals include pass framework compilation and analysis users.
