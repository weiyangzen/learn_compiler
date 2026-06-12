# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/ConstantPropagationAnalysis.h

## Purpose
This header declares sparse constant propagation analysis for MLIR's data-flow framework. It defines the lattice value used to represent known constants and the analysis that speculatively folds operations with constant operands.

## Important APIs/Data Structures
`ConstantValue` stores an optional constant `Attribute` and the `Dialect *` that can materialize it. It has explicit uninitialized and unknown-constant states, equality, printing, `getConstantValue`, `getConstantDialect`, and a static `join` that preserves equal constants and otherwise yields unknown. `SparseConstantPropagation` derives from `SparseForwardDataFlowAnalysis<Lattice<ConstantValue>>` and overrides `visitOperation` and `setToEntryState`.

## Control Flow
The analysis propagates constants forward over SSA values. Entry states are set by `setToEntryState`. For each operation, operand lattices are inspected; if operands are constant, the analysis attempts to use operation folding to infer result constants. Joins merge multiple incoming values by retaining only identical constants.

## Dependencies
It depends on `mlir/Analysis/DataFlow/SparseAnalysis.h` and `<optional>`. It uses MLIR attributes, dialects, operations, lattices, and forward sparse data-flow infrastructure.

## Integration Points
The analysis is designed to combine with dead-code analysis to form sparse conditional constant propagation. It can feed transformations that replace values with constants or simplify control flow based on known constants.

## Risks
`getConstantValue` and `getConstantDialect` assert if called on uninitialized states. Different constants collapse to unknown, so precision depends on stable equality and folding behavior. Dialect materialization is tracked separately and must remain valid for replacing constants later.

## Test/Build Signals
Tests should cover uninitialized, known, unknown, equal-join, and conflicting-join states; operation folding with constant operands; and interaction with dead-code analysis on branch-dependent constants.
