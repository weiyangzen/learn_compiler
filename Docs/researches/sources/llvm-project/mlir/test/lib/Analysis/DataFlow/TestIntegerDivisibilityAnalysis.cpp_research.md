# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestIntegerDivisibilityAnalysis.cpp

## Purpose

Implements `test-int-divisibility-analysis`, a pass that annotates query operations with integer divisibility information for their single operand.

## Important APIs and Data Structures

Uses `IntegerDivisibilityAnalysis`, `IntegerDivisibilityLattice`, `DeadCodeAnalysis`, `SparseConstantPropagation`, affine/arith dialect registration, and operations named `test.int_divisibility`.

## Control Flow

The pass collects query ops, runs a data-flow solver with dead-code, sparse constants, and divisibility analyses, then writes a `divisibility` string attribute such as `udiv = X, sdiv = Y` or `uninitialized`.

## Dependencies

Depends on MLIR data-flow analyses, affine and arith dialects, pass registry, builtin attributes, and raw string output.

## Integration Points

Part of `MLIRTestAnalysis`; exercised by tests that place `test.int_divisibility` markers in IR and FileCheck the annotated output.

## Risks

The pass assumes query ops have exactly one operand. Missing dead-code or sparse constant propagation would reduce analysis precision for branch/loop arguments.

## Test and Build Signals

Builds in `MLIRTestAnalysis`; runtime signal is expected `divisibility` attributes after running the pass.
