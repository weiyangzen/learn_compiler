# Research: sources/llvm-project/mlir/include/mlir/Analysis/SliceWalk.h

## Purpose
This header declares a lower-level depth-first slice walking API over MLIR values. It lets callers inspect each value in a backward slice and decide dynamically whether to interrupt, skip predecessor traversal, or advance to a custom set of next values.

## Important APIs/Data Structures
`WalkContinuation` carries a `WalkAction` and optional `SmallVector<Value>` next values. Actions are `Interrupt`, `AdvanceTo`, and `Skip`. It provides constructors from diagnostics to interrupt walks, static factories `interrupt`, `advanceTo`, and `skip`, predicates for each action, and `getNextValues`.

`WalkCallback` is a `function_ref<WalkContinuation(Value)>`. `walkSlice` starts from a `ValueRange` and invokes the callback during a depth-first slice traversal. `getControlFlowPredecessors` returns optional control-flow predecessor values for a value using MLIR control-flow interfaces.

## Control Flow
`walkSlice` begins with root values and performs a depth-first traversal. Each visited value is passed to the callback. If the callback returns `Interrupt`, traversal stops. If it returns `Skip`, traversal continues without adding predecessors of the current value. If it returns `AdvanceTo`, traversal adds the provided next values instead of the default predecessor set.

`getControlFlowPredecessors` computes predecessor values through `RegionBranchOpInterface`, `BranchOpInterface`, and `SelectLikeOpInterface`. It returns `nullopt` when no predecessors exist or required interface implementations are unavailable.

## Dependencies
The header includes `mlir/IR/ValueRange.h` and uses MLIR `Value`, `ValueRange`, `ArrayRef`, `SmallVector`, `Diagnostic`, `InFlightDiagnostic`, and `function_ref`. The control-flow predecessor helper depends conceptually on MLIR region/branch/select interfaces, though those interfaces are not included in this header.

## Integration Points
This API complements `SliceAnalysis.h` when callers need per-value control rather than whole operation sets. It integrates with diagnostics by allowing diagnostic-returning callbacks to interrupt a walk. Control-flow predecessor discovery provides a bridge from SSA value slicing to control-dependence-like traversal.

## Risks
Because callbacks can override traversal with arbitrary next values, callers are responsible for avoiding unsound omissions or unexpected cycles. `getControlFlowPredecessors` is interface-dependent and may return `nullopt` for operations that conceptually have predecessors but do not implement the expected interfaces.

## Test/Build Signals
Tests should cover interrupt, skip, and custom advance behavior; diagnostic conversion to interruption; traversal from multiple roots; control-flow predecessor discovery for region branch, branch, and select-like operations; and nullopt behavior when interfaces are absent.
