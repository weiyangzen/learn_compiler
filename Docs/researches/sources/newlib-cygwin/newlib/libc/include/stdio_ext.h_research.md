# Research: sources/newlib-cygwin/newlib/libc/include/stdio_ext.h

## Purpose
This Solaris-style extension header exposes functions for inspecting and controlling internal stdio stream state.

## Important APIs/data structures
It defines `FSETLOCKING_QUERY`, `FSETLOCKING_INTERNAL`, and `FSETLOCKING_BYCALLER`, declares `__fpurge` and `__fsetlocking`, and provides inline or macro accessors `__fbufsize`, `__freading`, `__fwriting`, `__freadable`, `__fwritable`, `__flbf`, and `__fpending`.

## Control flow
The header errors on RTEMS. GCC builds use elidable inline functions; non-GCC C builds also define macros over `FILE` internals.

## Dependencies
It includes `<stdio.h>` and directly reads `FILE` fields such as `_bf`, `_flags`, and `_p`.

## Integration points
Debugging and compatibility code can inspect stdio buffers through this header. It is tightly coupled to Newlib's `FILE` representation.

## Risks
Any `FILE` layout change can break these accessors. Since it exposes internals, it is less portable than standard stdio.

## Test/build signals
Compile tests should include this header after `<stdio.h>` and call each accessor. Runtime tests should verify pending bytes and read/write flags on streams in different modes.
