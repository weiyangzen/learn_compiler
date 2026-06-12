# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/Utils.h

## Purpose
`Utils.h` provides small convenience utilities for MLIR data-flow analyses. Its main job is to make it easy for user-defined analyses to load the baseline solver analyses that many sparse analyses assume.

## Important APIs/Data Structures
The file defines one inline function: `dataflow::loadBaselineAnalyses(DataFlowSolver &solver)`. It loads `DeadCodeAnalysis` and `SparseConstantPropagation` into the supplied solver.

## Control Flow
There is no independent algorithmic control flow. Calling `loadBaselineAnalyses` directly invokes `solver.load<dataflow::DeadCodeAnalysis>()` followed by `solver.load<dataflow::SparseConstantPropagation>()`. The solver later initializes and schedules those analyses as part of its normal fixed-point execution.

## Dependencies
The utility depends on `ConstantPropagationAnalysis.h`, `DeadCodeAnalysis.h`, and `DataFlowFramework.h`. It is tightly coupled to MLIR's data-flow solver API and to the current expectation that sparse user analyses need dead-code and constant-propagation information to run usefully.

## Integration Points
Passes or tests that construct a `DataFlowSolver` can call this helper before loading their custom analysis. It is especially relevant for sparse analyses that rely on executable-edge pruning or constant states but do not want to repeat boilerplate analysis loading.

## Risks
The comment labels this as an interim fix until the framework can provide a more robust solution. It only loads two analyses; analyses that also need integer ranges, predecessor state, or other facts must still load those explicitly. Because the function is inline and minimal, API churn in baseline analysis names or namespaces would break consumers at compile time.

## Test/Build Signals
Compile tests should catch renamed or removed baseline analyses. Functional tests for user analyses should compare behavior with and without the helper to ensure baseline analyses are required and sufficient for the intended scenario. The header guard suffix contains an apparent stale name referencing integer range analysis, which is harmless for compilation but a maintainability signal.
