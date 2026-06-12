# Research: sources/newlib-cygwin/libgloss/pru/do_global_dtors.c

## Purpose
Runs PRU global destructors from the linker-provided fini array.

## Important APIs/Data Structures
Uses `__fini_array_start` and `__fini_array_end` as a table of function pointers and exports `_do_global_dtors`.

## Control Flow
The function computes the table range, iterates over destructor pointers, casts each entry to a callable function pointer, and invokes it.

## Dependencies
Depends on linker symbols, `syscall.h` type definitions, and the startup code calling `_do_global_dtors` after `main`.

## Integration Points
Called by `pru/crt0.S` as part of normal program shutdown.

## Risks
Misaligned or incorrectly bounded fini arrays can call invalid addresses; destructor ordering must match the ABI expectation.

## Test/Build Signals
C++ global destructor tests linked with PRU `crt0.o` are the best runtime signal.
