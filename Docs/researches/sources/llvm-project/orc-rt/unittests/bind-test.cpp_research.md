# Research: sources/llvm-project/orc-rt/unittests/bind-test.cpp

## Purpose
Tests ORC runtime `bind_front` behavior as a lightweight front-binding utility compatible with functions, lambdas, move-only callables, and reference forwarding.

## Important APIs/data structures
Uses `orc_rt::bind_front`, `move_only_function`, and `OpCounter` from `CommonTestUtils.h` to count copies and moves.

## Control flow
Tests bind no arguments, some arguments, or all arguments to functions/lambdas, then invoke the bound callable. Copy/move tests bind `OpCounter` values and check construction/move/copy/destruction counts. Additional tests verify forwarding unbound lvalue references, binding function pointers, and binding a moved `move_only_function`.

## Dependencies
Depends on `orc-rt/bind.h`, `orc-rt/move_only_function.h`, `CommonTestUtils.h`, and GoogleTest.

## Integration points
The helper supports callback composition in ORC runtime code without depending on C++20 `std::bind_front`.

## Risks
Incorrect forwarding could add copies, reject move-only callables, or break reference parameters. Lifetime of bound objects is owned by the returned callable.

## Test/build signals
Passing confirms expected invocation semantics and minimal copy/move behavior for the covered cases.
