# Research: sources/newlib-cygwin/libgloss/mips/hal/__exit.c

## Purpose
Weak/default HAL exit endpoint for bare-metal MIPS programs.

## Important APIs/data structures
Exports `__exit(int32_t exit_code)`. It takes an exit code but performs no action.

## Control flow
The function immediately returns to its caller. In `hal/crt0.S`, `_exit` calls `__exit` and then executes a `break` loop if control returns.

## Dependencies
Depends only on `<stdint.h>`.

## Integration points
Provides a default implementation that boards, simulators, or debug transports may override with a stronger `__exit` to report program termination.

## Risks
Because the default returns, callers must have a fallback. In this tree the fallback is a breakpoint loop, which may be inappropriate outside a monitor/debugger.

## Test/build signals
Linking should succeed without a board-specific exit object. Runtime validation depends on whether a stronger `__exit` is linked; default behavior reaches the crt0 break loop.
