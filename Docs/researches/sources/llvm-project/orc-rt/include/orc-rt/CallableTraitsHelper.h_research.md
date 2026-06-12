# Research: sources/llvm-project/orc-rt/include/orc-rt/CallableTraitsHelper.h

## Purpose
Extracts return and argument types from callable types and forwards them into implementation templates.

## Important APIs/Data Structures
Defines `CallableTraitsHelper` specializations for functions, function pointers/references, member functions, const member functions, lambdas/functors via `operator()`, and `CallableArgInfo`.

## Control Flow
All behavior is compile-time template selection. The primary template decays callable types and inspects `operator()`; specializations normalize function signatures to `ImplT<RetT, ArgTs...>`.

## Dependencies
Depends on `<tuple>` and `<type_traits>`.

## Integration Points
Used by `Error.h` for handler traits and exception wrapping, and by `Session.h` to inspect async return callback argument shapes.

## Risks
Overloaded or templated `operator()` callables may not resolve through `decltype(&C::operator())`. Only simple callable forms are supported.

## Test/Build Signals
Template instantiation failures in error handling or session async helpers are the primary signal. Compile-time tests with lambdas, function pointers, and member functions are valuable.
