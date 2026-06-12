# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memclr.c

Purpose: Implements ARM EABI memory-clear helpers in terms of `__aeabi_memset`.

Important APIs/data structures: Defines `__aeabi_memclr` and aliases `__aeabi_memclr4`/`__aeabi_memclr8` to it using `_ATTRIBUTE((alias(...)))`.

Control flow: `__aeabi_memclr(dest, n)` declares `__aeabi_memset(dest, n, int c)` and calls it with zero as the fill value.

Dependencies: Includes `<stddef.h>` and `<_ansi.h>` for `size_t` and attribute support.

Integration points: Provides ABI symbols that compilers may emit for clearing memory, delegating to the AEABI memset implementation selected elsewhere.

Risks: The AEABI argument order is `dest, n, c`, so the delegation must not be confused with ISO C `memset(dest, c, n)`.

Test/build signals: Link tests should resolve `__aeabi_memclr`, `__aeabi_memclr4`, and `__aeabi_memclr8`; behavior should match zero fill for varied lengths.
