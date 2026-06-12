# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/AsyncTypes.h

## Purpose
Provides the public C++ include point for Async dialect type classes.

## Important APIs/Data Structures
The header includes generated type declarations through `AsyncOpsTypes.h.inc`.

## Control Flow
Consumers include this file to refer to async type classes before including operations or implementing type-dependent transformations.

## Dependencies
It depends on MLIR builtin attributes and types plus generated type declarations from `AsyncTypes.td`.

## Integration Points
Used by `Async.h`, async transforms, and runtime conversion code needing `TokenType`, `ValueType`, `GroupType`, and coroutine helper types.

## Risks
Generated type declarations must match type definitions and parser/printer implementations. Missing this header in clients often appears as unknown async type classes.

## Test/Build Signals
Successful generation/compilation of `AsyncOpsTypes.h.inc` and type parser/printer tests are the main signals.
