# Research: sources/llvm-project/mlir/lib/Transforms/SCCP.cpp

## Purpose

`SCCP.cpp` implements sparse conditional constant propagation for MLIR. The pass runs dataflow analyses that discover executable code and constant values, then rewrites values to materialized constants and erases newly dead operations when possible.

## Important APIs/Data Structures

- `DataFlowSolver` coordinates `DeadCodeAnalysis` and `SparseConstantPropagation`.
- `Lattice<ConstantValue>` is queried per SSA value to determine whether a constant was proven.
- `OperationFolder` materializes and uniques constants in a block.
- `OpBuilder` controls insertion points for constants.
- `wouldOpBeTriviallyDead()` decides whether fully replaced operations can be erased.

## Control Flow

`runOnOperation()` initializes a solver, loads dead-code and sparse-constant propagation analyses, and runs them on the current operation. On success, `rewrite()` traverses regions using a block worklist. For each operation, it tries to replace every result with a constant. If all results were replaced and the original operation is trivially dead, the operation is erased. Nested regions are added to the worklist, and block arguments are also replaced with constants at block start.

## Dependencies

The implementation depends on MLIR dataflow analyses, builders, dialect constant materialization, side-effect utilities via fold helpers, pass infrastructure, and generated SCCP pass declarations. It uses no local pass-specific persistent data structures beyond the rewrite worklist.

## Integration Points

The pass relies on dialects implementing constant materialization through `OperationFolder::getOrCreateConstant()`. It also depends on the generic dataflow lattice state produced by `SparseConstantPropagation`. It is a transformation pass rather than an analysis-only pass and does not mark analyses preserved.

## Risks

Only values with initialized lattice states and concrete constant attributes are replaced. If a dialect cannot materialize a constant of the required type, the value remains unchanged. The erasure path assumes all uses have been replaced before calling `erase()`. Region traversal uses a manual worklist, so nested regions are processed after their parent operations unless the parent is erased first.

## Test/Build Signals

Tests should check constant result replacement, block-argument replacement, dialect materialization failure behavior, erasure of trivially dead original ops, and solver failure propagation via `signalPassFailure()`. Build signals include the availability of dataflow analysis classes and generated `SCCPPassBase`.
