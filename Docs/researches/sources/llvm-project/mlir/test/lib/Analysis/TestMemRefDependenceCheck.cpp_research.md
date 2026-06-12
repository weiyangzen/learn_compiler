# Research: sources/llvm-project/mlir/test/lib/Analysis/TestMemRefDependenceCheck.cpp

## Purpose

Implements `test-memref-dependence-check`, a pass that reports affine memref dependence relationships.

## Important APIs and Data Structures

Uses affine dependence analysis utilities, affine structures, affine ops, and pass infrastructure. Key helper is `checkDependences`.

## Control Flow

The pass collects affine memory accesses in relevant scopes and invokes dependence checks, printing dependence information for test inspection.

## Dependencies

Depends on MLIR affine analysis libraries, affine dialect IR, and LLVM debug/raw output support.

## Integration Points

Compiled into `MLIRTestAnalysis`; supports regression tests for affine dependence analysis.

## Risks

Dependence results are sensitive to affine maps, loop bounds, symbols, and conservative failure modes. Output stability matters for FileCheck.

## Test and Build Signals

Build success plus expected output from `test-memref-dependence-check` pipelines.
