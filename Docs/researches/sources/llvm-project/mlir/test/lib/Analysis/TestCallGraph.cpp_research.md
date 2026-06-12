# Research: sources/llvm-project/mlir/test/lib/Analysis/TestCallGraph.cpp

## Purpose

Implements `test-print-callgraph`, a small pass that prints the MLIR call graph for a module.

## Important APIs and Data Structures

Uses `CallGraph`, `ModuleOp`, and pass infrastructure; the registered argument is `test-print-callgraph`.

## Control Flow

The pass obtains `CallGraph` as an analysis for the current module operation and prints it to stderr.

## Dependencies

Depends on MLIR call graph analysis, builtin module ops, and pass manager analysis plumbing.

## Integration Points

Part of `MLIRTestAnalysis`; used by call graph regression tests to validate symbol/callable discovery.

## Risks

Call graph output format and symbol traversal order are test-visible. Missing module-level rooting would make analysis unavailable.

## Test and Build Signals

Builds in `MLIRTestAnalysis`; runtime FileCheck matches the printed call graph.
