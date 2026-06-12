# Research: sources/llvm-project/mlir/unittests/Pass/AnalysisManagerTest.cpp

## Purpose
`AnalysisManagerTest.cpp` validates MLIR analysis caching, invalidation, child analysis management, custom invalidation, op-specific constructors, and dependency-aware invalidation.

## Important APIs and Data Structures
`ModuleAnalysisManager`, `AnalysisManager`, `PreservedAnalyses`, `getAnalysis`, `getCachedAnalysis`, `getChildAnalysis`, `getCachedChildAnalysis`, `invalidate`, and analysis constructors that accept `Operation *`, specific ops, or `AnalysisManager &`.

## Control Flow
Tests create modules and functions, query multiple dummy analyses, preserve selected analyses, invalidate managers, and inspect caches. Dependency tests build analyses that request other analyses during construction, then verify all dependent cached entries are invalidated unless their dependency graph is preserved. A two-constructor test confirms the dependency-aware constructor is preferred.

## Dependencies
Depends on MLIR pass analysis manager, func dialect, builders, builtin ops, pass/pass manager headers, and GoogleTest.

## Integration Points
Analysis managers back pass pipelines and nested pass execution. Correct invalidation prevents stale analyses while preserving expensive results when safe.

## Risks
Over-preservation can make passes consume stale state; over-invalidation hurts compile-time. Constructor selection matters for analyses that need to declare or materialize dependencies.

## Test and Build Signals
Passing `AnalysisManagerTest.*` confirms fine-grained preservation and dependency invalidation behavior.
