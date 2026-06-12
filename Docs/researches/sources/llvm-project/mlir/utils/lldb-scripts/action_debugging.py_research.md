# Research: sources/llvm-project/mlir/utils/lldb-scripts/action_debugging.py

## Purpose
This LLDB Python script installs an `mlir` command namespace for controlling MLIR action debugging from inside a live debugger session.

## Important APIs/Data Structures
`MlirDebug` owns the root argparse parser. Subcommand classes register controls, context/backtrace printing, cursor navigation, and breakpoint management. Global `breakpoints`, `nextid`, and `exprOptions` track script-level breakpoint wrappers and expression-evaluation settings.

## Control Flow
`__lldb_init_module()` registers the root command, creates startup and hook breakpoints, and asks each class with `register_mlir_subparser()` to add a subcommand. Command invocation parses shell-like arguments, dispatches to `process_options()`, and evaluates C API hooks such as `mlirDebuggerSetControl` or `mlirDebuggerCursorPrint` in the selected frame.

## Dependencies
Depends on LLDB's Python API plus `inspect`, `argparse`, `shlex`, and `sys`. Runtime requires the debuggee to expose MLIR debugger functions such as `mlirDebuggerAddTagBreakpoint`.

## Integration Points
Imported with LLDB `command script import`. It integrates with MLIR's action debugger runtime through expression calls and with LLDB breakpoints through `BreakpointCreateByName`.

## Risks
The script assumes symbols like `main` and `mlirDebuggerBreakpointHook` exist. Breakpoint handles are opaque strings from evaluated expressions, so invalid or stale handles can break enable/disable. The class names `CursorSelecPrevious` and `CursorSelecNext` contain typos but still register commands.

## Test/Build Signals
The main signal is LLDB printing that the `mlir` command has been installed. Functional validation requires a target linked with MLIR action-debugger hooks and successful execution of commands such as `mlir context`, `mlir break-on-tag`, and `mlir list`.
