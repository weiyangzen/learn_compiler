# Research: sources/newlib-cygwin/libgloss/or1k/or1k-internals.h

## Purpose
Declares internal OR1K runtime globals and typedefs shared across startup, exceptions, interrupts, timer, and multicore support.

## Important APIs/Data Structures
Defines stack globals, `OR1K_NUM_EXCEPTIONS`, exception and interrupt table typedefs, `_or1k_interrupt_handler`, `struct _or1k_reent`, `_or1k_reent`, `OR1K_REENT`, and `_or1k_reent_init`.

## Control Flow
Header-only file; preprocessor selects scalar or per-core declarations and `OR1K_REENT` indexing based on `__OR1K_MULTICORE__`.

## Dependencies
Depends on `<stdint.h>`, `<string.h>`, and `include/or1k-support.h`.

## Integration Points
Provides the shared internal ABI between `util.c`, `impure.c`, `exceptions.c`, `interrupts.c`, `timer.c`, and assembly dispatchers.

## Risks
Array dimensions and exception ID mapping must match the assembly dispatch math. Multicore declarations assume allocation happens during `_or1k_init` before use.

## Test/Build Signals
Compile every internal C source with and without `__OR1K_MULTICORE__`. Runtime timer and interrupt tests indirectly validate `OR1K_REENT` selection.
