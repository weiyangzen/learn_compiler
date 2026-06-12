# Research: sources/llvm-project/mlir/include/mlir/Analysis/DataFlow/LivenessAnalysis.h

## Purpose
This header declares sparse backward liveness analysis for MLIR values. It determines whether values are live because they affect memory, public function returns, or values that ultimately contribute to those effects.

## Important APIs/Data Structures
`Liveness` derives from `AbstractSparseLattice`, has an internal TypeID, an `isLive` flag, `print`, `markLive`, and `meet`. `LivenessAnalysis` derives from `SparseBackwardDataFlowAnalysis<Liveness>` and overrides `visitOperation`, `visitBranchOperand`, `visitCallOperand`, `setToExitState`, and `visitNonControlFlowArguments`. `RunLivenessAnalysis` is a convenience wrapper that owns a `DataFlowSolver` and exposes `getLiveness(Value)`.

## Control Flow
The analysis proceeds backward from exit states and effectful/publicly visible roots. Operation visits mark operands live when results are live or when the operation has relevant memory effects. Branch and call operands receive special handling for forwarded versus non-forwarded operands. Non-control-flow region arguments are handled separately.

## Dependencies
It includes `mlir/Analysis/DataFlow/SparseAnalysis.h` and `<optional>`. It uses MLIR data-flow solver infrastructure, sparse backward analysis hooks, values, operations, operands, block arguments, and region successors.

## Integration Points
Liveness feeds dead computation elimination and register-allocation-like reasoning. `RunLivenessAnalysis` provides a simple analysis wrapper for clients that do not want to manually configure a solver.

## Risks
The liveness definition is intentionally tied to memory effects and public function returns; private pure computations with unused results should be dead. Correctness depends on operation memory-effect modeling and call/branch operand forwarding logic. The sparse formulation relies on MLIR values being immutable.

## Test/Build Signals
Tests should cover memory-effect operands, public function returns, chains of computed values, branch operands, call operands, region arguments, and the convenience `RunLivenessAnalysis::getLiveness` API.
