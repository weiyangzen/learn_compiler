# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/IR/AsyncTypes.td

## Purpose
Defines Async dialect types and TableGen constraints.

## Important APIs/Data Structures
`Async_TokenType`, `Async_ValueType`, `Async_GroupType`, `Async_CoroIdType`, `Async_CoroHandleType`, and `Async_CoroStateType` are declared, along with constraints such as `Async_AnyValueOrTokenType` and `Async_AnyAsyncType`.

## Control Flow
ODS emits storage-less type classes and constraints. Ops in `AsyncOps.td` use these constraints to type tokens, async values, groups, and coroutine internals.

## Dependencies
It includes MLIR attr/type base definitions and the Async dialect definition.

## Integration Points
Generated type classes are included by `AsyncTypes.h` and referenced by async op definitions and transformation code.

## Risks
`async.value` wraps a payload type, so builders/verifiers must preserve payload consistency. Coroutine helper types are implementation details and should not leak into high-level IR unexpectedly.

## Test/Build Signals
Generated async type includes, type syntax documentation, and parser/printer tests for `!async.token`, `!async.value<T>`, and `!async.group` validate it.
