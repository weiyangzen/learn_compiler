# Research: sources/llvm-project/mlir/include/mlir/Debug/BreakpointManager.h

## Purpose

`BreakpointManager.h` defines the base abstractions for MLIR tracing/debug breakpoints and managers that match breakpoints against actions.

## Important APIs and Data Structures

`Breakpoint` stores enable state and a `TypeID`, exposes `isEnabled()`, `enable()`, `disable()`, `getTypeID()`, and pure virtual `print(raw_ostream &)`. `BreakpointBase<Derived>` supplies CRTP `classof` support. `BreakpointManager` stores a manager `TypeID` and declares `match(const Action &)`. `BreakpointManagerBase<Derived>` supplies manager CRTP casting support. An `operator<<` prints breakpoints.

## Control Flow

Concrete breakpoint types derive from `BreakpointBase`, and concrete managers derive from `BreakpointManagerBase`. During action execution, an `ExecutionContext` or caller asks managers to `match` an `Action`; managers return an enabled breakpoint pointer or null.

## Dependencies

The header includes `mlir/IR/Action.h` and `llvm/ADT/MapVector.h`. It depends on MLIR `Action`, LLVM `TypeID`, and raw output streams.

## Integration Points

This base layer is used by tag and file/line/column breakpoint managers, execution contexts, action logging, debugger hooks, and command-line debug setup.

## Risks

Breakpoint lifetime is owned by concrete managers but exposed as raw pointers, so callers must avoid retaining stale pointers. `TypeID` consistency is required for safe `isa`/`dyn_cast` behavior. Disabled breakpoints must never be reported as hits.

## Test and Build Signals

Build signals include all concrete breakpoint managers compiling against the base classes. Test signals include casting between base and derived breakpoint/manager types, enable/disable behavior, and formatted breakpoint printing.
