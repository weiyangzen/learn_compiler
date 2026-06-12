# Research: sources/llvm-project/polly/include/polly/DependenceInfo.h

## Purpose

`DependenceInfo.h` declares Polly's dependence-analysis interface for one `Scop`. It wraps ISL dependence results for read-after-write, write-after-read, write-after-write, reduction, and transitive reduction dependences, and exposes queries used by scheduling, parallelism checks, JSON import, maximal static expansion, and pass orchestration.

## Important APIs and Data Structures

- `Dependences` is the result container. It owns raw `isl_union_map *` members for `RAW`, `WAR`, `WAW`, `RED`, and `TC_RED`, plus a `ReductionDependencesMapTy` from `MemoryAccess *` to `isl_map *`.
- `Dependences::AnalysisLevel` controls granularity: statement, reference, or access. This is a critical precision/compile-time knob.
- `Dependences::Type` defines bitmask flags for selecting subsets of dependence relations through `getDependences(int Kinds)`.
- `Dependences::StatementToIslMapTy` maps `ScopStmt *` to alternative schedules for schedule-validity checking.
- `DependenceAnalysis::Result` lazily owns one `Dependences` object per analysis level and provides `getDependences`, `recomputeDependences`, and `abandonDependences`.
- `runDependenceAnalysis(Scop &S)` is the pass-style entry point.

## Control Flow

Users request a dependence level from `DependenceAnalysis::Result`; the result object computes or reuses the matching `Dependences`. Dependence construction is private to `DependenceAnalysis`, which calls `calculateDependences(Scop &S)` and may add privatization dependences. Consumers then query dependence subsets, validate schedules, or check whether the outermost dimension of a schedule can be parallel. If the SCoP is changed in a way that can add or break dependences, `abandonDependences()` invalidates cached data for later recomputation.

## Dependencies

The header depends on ISL C and C++ APIs (`isl_ctx`, `isl::union_map`, `isl::map`, `isl::schedule`) and LLVM containers (`DenseMap`). It forward-declares `Scop`, `ScopStmt`, and `MemoryAccess`, which keeps the interface decoupled from the full SCoP model while still tying results to Polly IR objects.

## Integration Points

Dependence analysis is a central service for schedule optimization, matmul optimization, manual loop transformations, JSON schedule import, maximal static expansion, and phase management. `OptAnalysisLevel` is an external configuration variable that lets pass setup choose default precision. `isValidSchedule` and `isParallel` are the primary correctness gates for transformations.

## Risks

The class mixes C++ ISL wrappers with raw owned `isl_*` pointers, so ownership discipline is essential. Cached results can become stale after access-relation, statement-domain, or statement-set changes unless `abandonDependences()` or `recomputeDependences()` is used. Reduction dependences are deliberately separated from normal dependences; consumers that ignore that distinction can either overconstrain schedules or generate unsafe parallel reductions.

## Test and Build Signals

Build failures would typically surface as ISL ownership/type mismatches or missing forward declarations in consumers. Behavioral tests should exercise schedule validity, parallelism detection, reduction handling, and recomputation after SCoP mutations. `print` and `dump` provide useful debug signals when comparing expected dependence maps in Polly tests.
