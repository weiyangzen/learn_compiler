# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/DenseAnalysis.h

## Purpose
This header declares reusable base classes for dense forward and backward data-flow analyses in MLIR. Dense analyses attach lattice state to program points and propagate state through operations, block edges, region-control-flow edges, and callgraph edges.

## Important APIs/Data Structures
`CallControlFlowAction` distinguishes entering a callee, exiting a callee, and external callees. `AbstractDenseLattice` derives from `AnalysisState` and provides virtual `join` and `meet`. `AbstractDenseForwardDataFlowAnalysis` and `AbstractDenseBackwardDataFlowAnalysis` implement type-erased solver integration and dispatch. Templated `DenseForwardDataFlowAnalysis<LatticeT>` and `DenseBackwardDataFlowAnalysis<LatticeT>` provide typed hooks for `visitOperation`, call control-flow transfer, region branch transfer, block transfer, lattice lookup, and entry/exit state setup.

## Control Flow
Forward analyses initialize program points, optionally union equivalent lattice anchors, and visit each program point by propagating state from predecessors/calls/regions or by invoking the operation transfer function. Backward analyses mirror this flow from successors/exit points toward predecessors. Both forms provide customization hooks for call-like operations, region-branch operations, and block-to-block edges.

## Dependencies
It depends on `DataFlowFramework.h`, `SymbolTable.h`, `CallInterfaces.h`, and `ControlFlowInterfaces.h`. Backward interprocedural flow uses a `SymbolTableCollection` for call resolution.

## Integration Points
Concrete dense analyses derive from these templates to implement lattice-specific transfer functions. The framework integrates with dead-code-aware solver scheduling and with MLIR's operation interfaces for call and region control flow.

## Risks
The abstract classes rely on derived lattices implementing meaningful `join` or `meet`; defaults return no change and can make an analysis inert if not overridden. Backward analysis notes that transfer functions are not currently invoked before operations with region or call interfaces, which derived analyses must account for. Incorrect custom call/region transfer hooks can produce unsound interprocedural results.

## Test/Build Signals
Tests should instantiate simple forward and backward dense analyses, verify propagation across blocks, calls, external calls, and region branches, and confirm equivalent lattice anchors reduce redundant state without losing precision. Solver convergence tests should cover custom join/meet behavior.
