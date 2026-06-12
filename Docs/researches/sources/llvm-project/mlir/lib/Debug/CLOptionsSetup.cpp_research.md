# Research: sources/llvm-project/mlir/lib/Debug/CLOptionsSetup.cpp

## Purpose
Connects MLIR debug command-line flags to runtime action handlers. It wires action logging, profiling, location filters, debugger hooks, and debug counters into an `MLIRContext`.

## Important APIs/data structures
`DebugConfigCLOptions` subclasses `DebugConfig` and owns command-line storage plus a `FileLineColLocBreakpointManager`. `DebugConfig::registerCLOptions` and `DebugConfig::createFromCLOptions` expose the managed static configuration. `InstallDebugHandler::Impl` owns `ExecutionContext`, optional `ActionLogger`, optional `ActionProfiler`, and output files.

## Control Flow
Static command-line options populate debug configuration. If logging, profiling, and debugger hook are all disabled, the installer only registers `DebugCounter` when active. Otherwise it creates an `ExecutionContext`, opens requested output files, registers observers, installs location filters into the logger, enables the debugger hook if requested, and registers the execution context as the MLIR action handler.

## Dependencies
Depends on MLIR debug counter, execution context, debugger hook, action observers, file utilities, `MLIRContext`, LLVM command-line support, `ManagedStatic`, and `ToolOutputFile`.

## Integration Points
This file is the user-facing command-line bridge for MLIR tracing. It integrates with `MLIRContext::registerActionHandler`, observer registration, and `openOutputFile`. Location filters parse through `FileLineColLocBreakpoint::parseFromString`.

## Risks
Debug counters are intentionally incompatible with action logging/profiling/debugger-hook mode and are disabled with an error diagnostic. Output-file failures abort handler setup. Location filter parsing exits the process on invalid input. The `errs()` registration messages are observable CLI behavior.

## Test/build signals
Build signal is `MLIRDebug`. Tests should exercise command-line registration, file-opening error paths, `-` output behavior through `openOutputFile`, location filtering, debug-counter-only mode, and combined logging/profiling/debugger setup.
