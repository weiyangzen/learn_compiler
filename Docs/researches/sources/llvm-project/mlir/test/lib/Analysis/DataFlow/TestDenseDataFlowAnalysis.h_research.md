# Research: sources/llvm-project/mlir/test/lib/Analysis/DataFlow/TestDenseDataFlowAnalysis.h

## Purpose

Provides shared helper lattices and an underlying-value sparse analysis used by the dense forward and backward data-flow test passes.

## Important APIs and Data Structures

Defines `UnderlyingValue`, `AdjacentAccess`, `AccessLatticeBase`, `UnderlyingValueLattice`, and `UnderlyingValueAnalysis`. Key APIs include `UnderlyingValue::join`, `AccessLatticeBase::merge/set/setKnownToUnknown/getAdjacentAccess`, and `UnderlyingValueAnalysis::getMostUnderlyingValue`.

## Control Flow

The sparse `UnderlyingValueAnalysis` seeds entry values to themselves, marks operation results unknown, and follows forwarding until a stable underlying SSA value is found. Dense memory-access analyses use the shared access lattice to map underlying values to deterministic sets of adjacent operations.

## Dependencies

Depends on MLIR data-flow framework, sparse analysis support, `mlir::Value`, LLVM DenseMap/SetVector-style containers, and raw_ostream printing.

## Integration Points

Included by `TestDenseForwardDataFlowAnalysis.cpp` and `TestDenseBackwardDataFlowAnalysis.cpp`; it centralizes common lattice behavior for test passes registered into `MLIRTestAnalysis`.

## Risks

The distinction between uninitialized, known unknown, and concrete underlying values drives solver convergence. Incorrect join semantics or nondeterministic access ordering would make tests flaky or unsound.

## Test and Build Signals

Build signal is successful compilation of the test analysis library. Runtime signal appears through `test-last-modified` and `test-next-access` passes that print or annotate access results.
