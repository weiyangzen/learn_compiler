# Research: sources/llvm-project/mlir/test/lib/Analysis/TestDataFlowFramework.cpp

## Purpose

Implements small custom data-flow analyses used to test the generic MLIR data-flow framework and staged solver execution.

## Important APIs and Data Structures

Defines `FooState`, `FooAnalysis`, `BarState`, `BarAnalysis`, `TestFooAnalysisPass`, and `TestStagedAnalysesPass`. Uses `DataFlowAnalysis`, `AnalysisState`, `ProgramPoint`, `DataFlowSolver`, and `func::FuncOp`.

## Control Flow

`FooAnalysis` propagates an integer through a single-region function, joining predecessors by XOR and XORing any `foo` attribute on operations. `BarAnalysis`, loaded after `FooAnalysis`, tracks whether all observed tagged `FooState` values are non-multiples of four. The passes either print tag-to-state mappings or annotate tagged operations with `foo_state` and `bar_state`.

## Dependencies

Depends on MLIR data-flow framework, func dialect ops, builders, pass infrastructure, and integer/string attributes.

## Integration Points

Built into `MLIRTestAnalysis`; used by framework tests for solver initialization, block/program-point scheduling, state propagation, and staged analysis execution.

## Risks

The analyses intentionally assume one region and no nested regions; applying them outside that shape emits errors. Running `BarAnalysis` before `FooAnalysis` convergence can permanently poison monotonic state, which is the staged behavior under test.

## Test and Build Signals

Build signal is the test analysis library; runtime signals are `test-foo-analysis` stderr output and `test-staged-analyses` operation attributes checked by FileCheck.
