# Research: sources/llvm-project/mlir/include/mlir/Debug/Observers/ActionLogging.h

## Purpose

This header declares `ActionLogger`, an `ExecutionContext` observer that logs MLIR action execution.

## Important APIs and Data Structures

`ActionLogger` derives from `ExecutionContext::Observer` and implements `beforeExecute` and `afterExecute`. It stores a `raw_ostream &`, booleans controlling action, breakpoint, and IR-unit printing, plus optional breakpoint-manager filters. `addBreakpointManager(const BreakpointManager *)` registers filters.

## Control Flow

Before and after each action, the execution context calls the logger. The logger checks whether the action should be logged, optionally requiring a match from one of its breakpoint managers, and then prints action/breakpoint/IR-unit information according to its flags.

## Dependencies

The header depends on breakpoint managers, execution context, actions, LLVM small vectors, and raw output streams.

## Integration Points

`ActionLogger` is installed by debug configuration when action logging is requested, and location filters from `DebugConfig` can restrict which actions are logged.

## Risks

Logging can be called concurrently under MLIR multithreading, so implementation must avoid corrupt output or shared state. Filtering by breakpoint managers uses non-owning pointers. Printing IR units can be expensive and verbose.

## Test and Build Signals

Build signals include observer implementation compilation. Test signals include before/after log records, flag-controlled output, breakpoint-filtered logging, and valid output to stdout or files.
