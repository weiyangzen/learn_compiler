# Research: sources/newlib-cygwin/libgloss/or1k/exceptions-asm.S

## Purpose
Implements the common OR1K assembly exception dispatcher that saves state and calls registered C handlers.

## Important APIs/Data Structures
Exports `_or1k_exception_handler`. Uses `_or1k_exception_handler_table`, `_or1k_exception_level`, impure pointer globals, and a 136-byte exception frame layout matching `crt0.S`.

## Control Flow
The handler saves GPRs plus EPCR/ESR, switches the active newlib reentrancy pointer to the exception context, maps the vector address to an exception-table index, loads the registered handler for the current core when multicore is enabled, calls it with the exception PC, restores the normal impure pointer and saved registers, decrements nesting level, and returns with `l.rfe`. If no handler is registered, it calls `exit` with the exception PC.

## Dependencies
Depends on `or1k-asm.h`, `or1k-sprs.h`, and globals initialized by `exceptions.c`, `impure.c`, `util.c`, and `crt0.S`.

## Integration Points
Receives control from vector stubs in `crt0.S`; dispatch table entries are installed by `or1k_exception_handler_add` and timer/interrupt setup.

## Risks
Frame-size drift with `crt0.S` would corrupt register restore. Calling `exit` for unset handlers may hide the original trap type unless the exit code is inspected.

## Test/Build Signals
Tests should install handlers for several vector IDs, trigger timer/external/software exceptions, and verify register/impure restoration after return.
