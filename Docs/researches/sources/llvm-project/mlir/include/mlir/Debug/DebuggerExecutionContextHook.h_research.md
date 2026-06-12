# Research: sources/llvm-project/mlir/include/mlir/Debug/DebuggerExecutionContextHook.h

## Purpose

This header exposes C ABI hooks used by external debuggers to inspect and control an MLIR tracing `ExecutionContext`.

## Important APIs and Data Structures

Opaque handles `BreakpointHandle` and `irunitHandle` represent debugger-visible breakpoints and IR units. C functions control execution (`mlirDebuggerSetControl`), print context/backtrace, navigate an IR-unit cursor, enable/disable breakpoints, add tag/rewrite-pattern/file-line-column breakpoints, and select cursor parents/children/next/previous units. The C++ API `setupDebuggerExecutionContextHook(tracing::ExecutionContext &)` installs the hook callback.

## Control Flow

An execution context is configured with debugger hooks. When a breakpoint is hit, debugger code can inspect the current action stack and context, move a cursor through IR units, add or toggle breakpoints, and choose the next control action such as apply, skip, step, next, or finish.

## Dependencies

The header includes `mlir-c/IR.h`, `mlir/Debug/ExecutionContext.h`, and LLVM compiler support. It depends on stable C linkage for debugger integration and on tracing breakpoint managers.

## Integration Points

This file is the bridge between MLIR tracing internals and debuggers such as gdb or lldb, complementing `CLOptionsSetup.h` debugger-action-hook support.

## Risks

C ABI functions must remain stable and tolerate invalid debugger input. Cursor navigation must handle absent parents, out-of-range children, and null next/previous units. Control integer values must match `ExecutionContext::Control`.

## Test and Build Signals

Build signals include C/C++ linkage and debugger-hook implementation availability. Test signals include debugger-driven stepping, breakpoint addition/toggling, context printing, backtrace printing, and robust cursor navigation.
