# Research: sources/llvm-project/orc-rt/unittests/ScopeExitTest.cpp

## Purpose
Tests ORC runtime scope-exit utility behavior: construction, automatic execution at scope exit, explicit release, and support for move-only callable objects.

## Important APIs/data structures
The central API is `orc_rt::make_scope_exit`, returning an RAII object with `release()`. The tests use lambdas and a local move-only functor with deleted copy construction by omission and default move construction.

## Control flow
`Noop` verifies construction with an empty lambda. `OnScopeExit` creates a guard inside a nested block and checks that the callback runs only when the block exits. `Release` calls `release()` before leaving scope and expects the callback not to run. `MoveOnlyFunctionObject` constructs a guard from a move-only object to validate forwarding/storage.

## Dependencies
Depends on `orc-rt/ScopeExit.h` and GoogleTest only.

## Integration points
`ScopeExit` is a general cleanup primitive for ORC runtime code, especially for early-return cleanup and exception-free rollback-style control flow.

## Risks
The release path must be idempotent enough to avoid double cleanup, and callable storage must not require copyability. Any destructor behavior change could affect resource-management code throughout ORC runtime.

## Test/build signals
Passing this file confirms the basic RAII contract: delayed execution, suppressed execution after release, and move-only callable compatibility.
