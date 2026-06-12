# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestDeadCodeAnalysis.cpp

## Purpose

Implements `test-dead-code-analysis`, a test pass for MLIR data-flow dead code analysis with a minimal constant propagation provider.

## Important APIs and Data Structures

Defines `ConstantAnalysis`, `printAnalysisResults`, and `TestDeadCodeAnalysisPass`. It uses `DeadCodeAnalysis`, `ConstantValue`, `Executable`, `PredecessorState`, `DataFlowSolver`, and MLIR matcher utilities.

## Control Flow

`ConstantAnalysis` marks constant op results with known attributes and all other results/region arguments unknown. The pass loads `DeadCodeAnalysis` and this constant analysis, runs the solver, then prints liveness for tagged ops, blocks, CFG edges, region predecessors, and op predecessors.

## Dependencies

Depends on MLIR data-flow constant propagation/dead-code headers, IR matchers, pass infrastructure, and raw error output.

## Integration Points

Compiled into the MLIR test analysis library and used by regression tests to inspect executable blocks and predecessor tracking in the generic data-flow framework.

## Risks

If constants are not provided accurately, dead-code pruning can differ from expected branch feasibility. The printer must also handle absent lattice states as dead without crashing.

## Test and Build Signals

Builds as part of `MLIRTestAnalysis`; runtime tests check the textual diagnostics emitted by the `test-dead-code-analysis` pass.
