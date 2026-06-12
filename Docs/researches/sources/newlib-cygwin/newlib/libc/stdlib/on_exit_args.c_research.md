# Research: sources/newlib-cygwin/newlib/libc/stdlib/on_exit_args.c

## Purpose
Supplies a static `_on_exit_args` instance for `_REENT_SMALL` builds so argument-carrying exit handlers can use the guaranteed initial exit slots without heap allocation.

## Important APIs/Data Structures
Defines `struct _on_exit_args * const __on_exit_args` when `_REENT_SMALL` is enabled. The static object contains callback arguments, DSO handles, and bitmaps managed by exit registration code.

## Control Flow
There is no runtime flow beyond static initialization. The exported pointer aliases `_on_exit_args_instance`.

## Dependencies
Includes `<reent.h>` for `struct _on_exit_args` and `_NULL`.

## Integration Points
`on_exit.c` and C++ destructor registration force this object into the link when argument-bearing exit handlers are needed. `__register_exitproc` can use it instead of allocating the first argument table.

## Risks
Only active under `_REENT_SMALL`; other builds must not expect the symbol. Layout must remain synchronized with the `_on_exit_args` definition in reentrancy headers.

## Test/Build Signals
Build signals are configuration-based: `_REENT_SMALL` should define the symbol, normal builds should not. Runtime tests should register up to the initial slot count under no-malloc conditions.
