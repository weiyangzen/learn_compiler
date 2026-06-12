# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/SparseAnalysis.h

## Purpose
`SparseAnalysis.h` defines MLIR's reusable sparse data-flow analysis scaffolding. Sparse analyses attach lattice state to SSA values rather than every dense program point, then propagate those states through use-def chains, control-flow interfaces, call interfaces, and region branch interfaces. The file covers both forward and backward analysis templates and their type-erased base classes.

## Important APIs/Data Structures
`AbstractSparseLattice` is an `AnalysisState` anchored only on `Value`. It provides virtual `join`, `meet`, `onUpdate`, and `useDefSubscribe` hooks. `Lattice<ValueT>` stores a concrete lattice element and requires `ValueT::join`, equality, `print`, and optionally `ValueT::meet`.

`AbstractSparseForwardDataFlowAnalysis` defines initialization, program-point visitation, lattice lookup, entry-state forcing, call handling, callable handling, and region successor propagation. `SparseForwardDataFlowAnalysis<StateT>` is the typed wrapper that exposes `visitOperation`, `visitExternalCall`, `visitNonControlFlowArguments`, and `setToEntryState`.

`AbstractSparseBackwardDataFlowAnalysis` mirrors this for backward propagation, with exit-state forcing, operand-focused call/branch hooks, and callable visitation. `SparseBackwardDataFlowAnalysis<StateT>` provides typed wrappers around operand/result lattice arrays.

## Control Flow
Forward initialization visits owners of SSA values, then `visit` decides whether a point is a block start, a call, a region-control-flow operation, or a normal operation. Operand lattices are read with dependencies, result lattices are updated with joins, and changed states enqueue downstream users or dependent program points.

Backward analysis starts from nested operations and blocks, walks bottom-to-top, and propagates information from results, successor block arguments, return values, and call results back to operands. External calls and unknown call sites default to conservative exit or entry behavior unless subclasses override.

## Dependencies
The header depends on `DataFlowFramework.h`, MLIR symbol tables, `CallInterfaces`, `ControlFlowInterfaces`, and LLVM pointer-set containers. It assumes companion analyses such as dead-code, predecessor, and call-control analysis are available through the solver when precise control-flow or callgraph propagation is needed.

## Integration Points
Concrete MLIR analyses subclass `SparseForwardDataFlowAnalysis<StateT>` or `SparseBackwardDataFlowAnalysis<StateT>`, define a lattice type, and implement the transfer hooks. The classes integrate with `DataFlowSolver` through `getOrCreate`, dependency tracking, `propagateIfChanged`, and `ProgramPoint` scheduling.

## Risks
The typed wrappers use `reinterpret_cast` on arrays of abstract lattice pointers, so `StateT` correctness is enforced by solver usage and static inheritance checks rather than runtime checks. Lattice `join`/`meet` must be monotonic; assertions catch violations only in assertion-enabled builds. Unknown calls, unknown return sites, and non-control-flow region inputs are conservatively pessimistic by default and can reduce precision. Missing baseline analyses can leave dependencies uninitialized or prune control flow incorrectly.

## Test/Build Signals
Compile-time signals include template instantiation failures when `StateT` is not an `AbstractSparseLattice` or lattice values lack required methods. Runtime debug builds assert monotonicity, size agreement, and valid program-point assumptions. Useful tests should cover forward and backward propagation across blocks, calls, callable ops, external calls, region branch ops, and use-def subscriber re-enqueue behavior.
