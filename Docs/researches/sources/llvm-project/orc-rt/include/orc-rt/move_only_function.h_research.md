# Research: sources/llvm-project/orc-rt/include/orc-rt/move_only_function.h

## Purpose
Implements a simple move-only type-erased callable wrapper for runtime callbacks that may capture move-only state, predating or avoiding a dependency on `std::move_only_function`.

## Important APIs and Data Structures
Important types are `move_only_function<RetT(ArgTs...)>`, `move_only_function<RetT(ArgTs...) const>`, and internal `GenericCallable`/`GenericConstCallable` implementations. The wrapper supports construction from callables, move construction/assignment, boolean conversion, and invocation.

## Control Flow
Construction stores a callable in a heap-allocated type-erased implementation. Move transfers ownership of that implementation. Invocation dispatches through the virtual `operator()` for mutable or const signatures.

## Dependencies
Depends on `<memory>` and type traits. It is used broadly by ORC-RT asynchronous APIs where callbacks must be movable but not necessarily copyable.

## Integration Points
`SimpleSymbolTable::MutatorFn`, `TaskGroup` callbacks, wrapper-function result handlers, service callbacks, and test utilities all rely on this local function wrapper.

## Risks
Risks include invoking an empty function, heap allocation overhead in hot paths, missing small-buffer optimization, and incomplete compatibility with the standard facility. Const and non-const specializations must stay behaviorally aligned.

## Test and Build Signals
Build signals are successful callback-heavy template compilation. Test signals include move_only_function unit tests plus dispatcher, session, SPSCI, and service tests that move callbacks through asynchronous paths.
