# Research: sources/llvm-project/mlir/lib/Analysis/DataFlow/DenseAnalysis.cpp

## Purpose
Implements shared dense forward and backward dataflow mechanics over MLIR program points, including blocks, operations, calls, and region-branch control flow.

## Important APIs/data structures
`AbstractDenseForwardDataFlowAnalysis` and `AbstractDenseBackwardDataFlowAnalysis` manage dense lattices attached to program points. They use `Executable`, `PredecessorState`, `CFGEdge`, `RegionBranchOpInterface`, `CallOpInterface`, and `CallableOpInterface`. Hook methods such as `visitOperationImpl`, `visitBlockTransfer`, `visitCallControlFlowTransfer`, and `visitRegionBranchControlFlowTransfer` are supplied by concrete analyses.

## Control Flow
Forward analysis initializes equivalent lattice anchors, visits the top op, blocks, and operations in order, skips non-executable blocks, propagates through region branches and calls specially, and joins predecessor terminator states into block-start states. Backward analysis mirrors this in reverse order, using successors or callable/region exits to compute before-states. Both directions use `PredecessorState` to model known callsites or return sites and fall back to entry/exit pessimistic states when control flow cannot be resolved.

## Dependencies
Depends on dense analysis headers, dead-code analysis, dataflow framework, MLIR block/operation/region APIs, call/control-flow interfaces, and LLVM utilities.

## Integration Points
Concrete dense analyses inherit this code to focus on transfer functions while reusing MLIR-aware CFG, region, and call handling. It integrates tightly with dead-code analysis for executability and interprocedural predecessor information.

## Risks
Interprocedural precision depends on `DataFlowSolver` config and known predecessor completeness. Region-branch transfer logic is complex and sensitive to parent versus region branch points. Non-executable blocks are skipped, so executable state initialization must be correct.

## Test/build signals
Tests should cover forward and backward propagation through straight-line blocks, CFG joins, skipped dead edges, callable entry/exit, external calls, region branch parent-to-region and region-to-parent arcs, and non-interprocedural fallback.
