# Research: sources/llvm-project/mlir/test/lib/Analysis/TestTopologicalSort.cpp

## Purpose

Implements `test-topological-sort-analysis`, a module pass that computes topological ordering for selected operations.

## Important APIs and Data Structures

Uses `computeTopologicalSorting`, `ModuleOp`, `OpBuilder`, and attributes `root`, `selected`, `ordered`, and `pos`.

## Control Flow

For each root-marked operation, it collects nested selected operations, optionally respecting explicit initial order, computes a topological sorting, and writes index attributes. Missing indices or unschedulable cycles signal pass failure.

## Dependencies

Depends on MLIR topological sort utilities, builtin module ops, builders, and pass infrastructure.

## Integration Points

Part of `MLIRTestAnalysis`; used by tests that check dependency-respecting operation order annotations.

## Risks

Invalid test inputs can skip and fail the pass. The result depends on selected-op collection order when no explicit ordering is provided.

## Test and Build Signals

Builds in `MLIRTestAnalysis`; runtime signal is `pos` attributes or expected errors checked by FileCheck.
