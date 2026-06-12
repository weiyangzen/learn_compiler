# Research: sources/llvm-project/orc-rt/include/orc-rt/ScopeExit.h

## Purpose
Provides a small RAII scope-exit utility.

## Important APIs/Data Structures
Defines `detail::ScopeExitRunner<Fn>` and factory `make_scope_exit`.

## Control Flow
The runner stores a callable and runs it on destruction if still engaged. Calling `release` disables execution. The runner is non-copyable and non-movable.

## Dependencies
Depends on `<type_traits>` and `<utility>`.

## Integration Points
Used by implementation files that need cleanup on early return without adding a broader dependency.

## Risks
Destructors call `F()` without catching exceptions; throwing during stack unwinding would terminate. Non-movability means it cannot be returned or stored in containers.

## Test/Build Signals
Tests should cover normal execution, release suppression, and compile-time non-copyability/non-movability.
