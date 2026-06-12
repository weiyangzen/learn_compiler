# Research: sources/llvm-project/orc-rt/unittests/move_only_function-test.cpp

## Purpose
Tests ORC runtime `move_only_function` as a move-only callable wrapper with support for references, move-only arguments, captures, const-call signatures, boolean state, and copy-initialization behavior.

## Important APIs/data structures
Uses `orc_rt::move_only_function<R(Args...)>` and `move_only_function<void() const>`. Local helper types include move-only callables, copy counters, uncopyable arguments, const/non-const call counters, and a type that records accidental moves.

## Control flow
Tests construct wrappers from lambdas and callable objects, move-construct and move-assign them, self-move, reset to empty, and invoke with lvalue/rvalue references and `std::unique_ptr`. Capture tests cover increasing capture sizes. Forwarding tests count copies for by-value and by-reference call signatures. Constness tests verify signature constness controls which callable overload is used.

## Dependencies
Depends on `orc-rt/move_only_function.h`, GoogleTest, and standard memory utilities.

## Integration points
`move_only_function` is used heavily for asynchronous callbacks in wrapper functions, sessions, services, task dispatch, and scope utilities.

## Risks
Type erasure must preserve move-only semantics, reference forwarding, callable constness, and small-object storage behavior without accidental copies or invalid self-move state.

## Test/build signals
Passing signals the callable wrapper can safely replace `std::function` where move-only captures and ORC callback lifetimes are required.
