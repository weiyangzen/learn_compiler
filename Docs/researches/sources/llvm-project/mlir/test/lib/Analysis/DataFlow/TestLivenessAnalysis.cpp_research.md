# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestLivenessAnalysis.cpp

## Purpose

Implements `test-liveness-analysis`, a pass that prints sparse data-flow liveness for tagged operands, results, and region block arguments.

## Important APIs and Data Structures

Uses `RunLivenessAnalysis`, `Liveness`, `DataFlowFramework`, `SymbolTable`, pass infrastructure, and `tag` string attributes.

## Control Flow

For each operation carrying `tag`, the pass queries liveness for operands, results, and nested region block arguments, then prints a structured report to stdout.

## Dependencies

Depends on MLIR liveness data-flow analysis, pass manager analysis caching, builtin attributes, operation walking, and LLVM output helpers.

## Integration Points

Built into `MLIRTestAnalysis` for regression tests that inspect liveness propagation across SSA values and regions.

## Risks

The pass asserts that every queried value has a liveness lattice, so missing analysis coverage will fail loudly. Output is order- and formatting-sensitive.

## Test and Build Signals

Successful build plus FileCheck over output from `test-liveness-analysis`.
