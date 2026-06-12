# Research: sources/llvm-project/mlir/lib/Debug/Observers/ActionLogging.cpp

## Purpose
Implements a tracing observer that logs MLIR action begin, skip, and completion events to a stream.

## Important APIs/data structures
`ActionLogger::shouldLog`, `beforeExecute`, and `afterExecute` are the key APIs. Logger configuration controls breakpoint filtering, breakpoint text, action detail printing, and IR unit printing.

## Control Flow
Before execution, the logger filters against registered breakpoint managers, determines thread name or ID, prints whether the action begins or is skipped, optionally prints breakpoint and IR context, and emits a line. After execution, it logs completion for the same filtered action set.

## Dependencies
Depends on MLIR action and breakpoint manager APIs plus LLVM threading, interleaved-range, and raw stream support.

## Integration Points
Created by `InstallDebugHandler` for `--log-actions-to` and registered as an `ExecutionContext::Observer`. Location filters in `CLOptionsSetup.cpp` add breakpoint managers that gate logging.

## Risks
Output is unstructured text and includes thread identifiers, so tests must avoid brittle exact thread names. Filtering calls `BreakpointManager::match` independently from execution breakpoints, so filter semantics must stay aligned with breakpoint manager behavior.

## Test/build signals
Tests should check begin/skip/completed lines, action tag versus full action printing, IR unit printing, breakpoint text, and filtering by file-location breakpoint.
