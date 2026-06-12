# Research: sources/llvm-project/mlir/test/lib/Analysis/TestLiveness.cpp

## Purpose

Implements `test-print-liveness`, a legacy liveness-analysis printer for operations with symbol names.

## Important APIs and Data Structures

Uses `Liveness`, `SymbolTable`, and pass infrastructure.

## Control Flow

The pass walks symbol operations, obtains liveness for each operation/region through the analysis, and prints it for inspection.

## Dependencies

Depends on MLIR liveness analysis, symbol table support, IR walking, and pass registration.

## Integration Points

Compiled into `MLIRTestAnalysis`; complements the data-flow liveness test by covering the non-data-flow liveness analysis API.

## Risks

Primarily output-format risk; tests expect stable printing. Symbol filtering must match the IR patterns used by tests.

## Test and Build Signals

Build success and FileCheck over `test-print-liveness` output.
