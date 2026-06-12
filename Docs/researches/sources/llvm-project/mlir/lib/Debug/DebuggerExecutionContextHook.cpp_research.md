# Research: sources/llvm-project/mlir/lib/Debug/DebuggerExecutionContextHook.cpp

## Purpose
Provides a debugger-facing hook for controlling MLIR action execution, inspecting action context, navigating IR units, and managing breakpoints from an external debugger.

## Important APIs/data structures
`DebuggerState` stores current control mode, tag and file/line/column breakpoint managers, breakpoint ID map, active action stack, and cursor `IRUnit`. Extern "C" functions expose control, context printing, backtrace printing, cursor navigation, and breakpoint creation. `DebuggerObserver` keeps state synchronized with `ExecutionContext`.

## Control Flow
`setupDebuggerExecutionContextHook` installs a callback, observer, and breakpoint managers into an `ExecutionContext`. When a breakpoint or stepping event occurs, `debuggerCallBackFunction` records the active stack, prints the action, calls the noinline `mlirDebuggerBreakpointHook`, and returns the control value set by the debugger.

## Dependencies
Depends on MLIR debug execution context, file/line/column and tag breakpoint managers, IR unit printing, and LLVM thread-local storage attributes.

## Integration Points
The exported C functions are intended for debugger scripts or interactive debugger calls. `preventLinkerDeadCodeElim` keeps the symbols reachable. The hook is enabled through `CLOptionsSetup.cpp` when `--mlir-enable-debugger-hook` is active.

## Risks
The state is thread-local, so debugger commands must target the thread at the breakpoint. Cursor navigation assumes valid operation, block, and region relationships. Breakpoint handles are raw reinterpret-cast pointers, so misuse from external tooling can crash the process.

## Test/build signals
Build verifies exported symbols and integration with `MLIRDebug`. Runtime tests should validate stepping controls, action backtraces, context selection, cursor parent/child/next/previous behavior, and both tag and file-location breakpoint hits.
