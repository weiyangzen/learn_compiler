# Research: sources/llvm-project/mlir/include/mlir/Debug/ExecutionContext.h

## Purpose

`ExecutionContext.h` declares the central tracing execution controller for MLIR actions, including breakpoint matching, stepping control, active action stack tracking, and observer notification.

## Important APIs and Data Structures

`ActionActiveStack` stores a parent pointer, current `Action`, depth, optional `Breakpoint *`, and printing/dumping helpers. `ExecutionContext` defines `Control` values `Apply`, `Skip`, `Step`, `Next`, and `Finish`; `CallbackTy`; nested `Observer` with `beforeExecute` and `afterExecute`; `registerObserver`; `addBreakpointManager`; and call operator `operator()(function_ref<void()>, const Action &)`.

## Control Flow

When MLIR dispatches an action, the execution context builds an active stack entry, queries registered breakpoint managers, applies stepping/depth state, invokes a control callback on breakpoint or step conditions, notifies observers before execution, optionally runs the transform, and notifies observers after execution if it ran.

## Dependencies

The header includes breakpoint manager support, MLIR actions, and LLVM `SmallVector`. It depends on optional state, callback references, observers, and action context IR units.

## Integration Points

Execution contexts are installed into `MLIRContext` action handling by debug setup code. They coordinate tag/location breakpoints, action logging, profiling, debugger hooks, and debug counters.

## Risks

Observer callbacks may run concurrently when MLIR multithreading is enabled, so observers must be thread-safe. Breakpoint managers and observers are non-owning raw pointers. Step/next/finish depth handling must match debugger expectations for nested actions.

## Test and Build Signals

Build signals include compilation with action handling and breakpoint managers. Test signals include apply/skip/step/next/finish behavior, nested action backtraces, observer ordering, breakpoint hits, and multi-threaded observer safety.
