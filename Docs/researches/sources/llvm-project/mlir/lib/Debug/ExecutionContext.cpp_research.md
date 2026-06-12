# Research: sources/llvm-project/mlir/lib/Debug/ExecutionContext.cpp

## Purpose
Implements the tracing execution context that wraps MLIR actions, tracks nested action stacks, handles breakpoints and step controls, and notifies observers.

## Important APIs/data structures
`ActionActiveStack` records parent stack, action, depth, and breakpoint. `ExecutionContext` registers observers and breakpoint managers and implements the action-handler `operator()`. A thread-local `actionStack` stores the current nested action chain.

## Control Flow
For each action, the handler pushes a stack frame with RAII cleanup, searches breakpoint managers for the first match, invokes the debugger/control callback when appropriate, notifies observers before execution, optionally runs the transform, notifies observers after execution, and may invoke control again for step/next/finish behavior.

## Dependencies
Depends on `mlir/Debug/ExecutionContext.h`, LLVM `ScopeExit`, and formatting helpers.

## Integration Points
Registered into `MLIRContext` by `InstallDebugHandler`. Observers such as action logger/profiler and debugger state observers receive before/after callbacks. Breakpoint managers provide `match(action)` decisions.

## Risks
Only the first matching breakpoint is surfaced. `depthToBreak` control logic is depth-based, so nested action structure changes can alter debugger stepping behavior. Observers are raw pointers and must outlive registration.

## Test/build signals
Tests should cover observer ordering, skip/apply behavior, nested action stack restoration, step/next/finish depth transitions, and breakpoint matching precedence.
