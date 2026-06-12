# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memset.c

Purpose: Provides the softfp C implementation of AEABI memset helpers and defers non-softfp to assembly.

Important APIs/data structures: Defines `__aeabi_memset` and aliases `__aeabi_memset4`/`__aeabi_memset8` in softfp builds.

Control flow: Calls standard `memset(dest, c, n)` but receives arguments as `dest, n, c`, explicitly swapping count and byte value relative to C `memset`.

Dependencies: Includes `<stddef.h>` and `<_ansi.h>`; guard must match `aeabi_memset-soft.S`.

Integration points: Supplies AEABI symbols for compiler libcalls and works with `aeabi_memclr.c`.

Risks: Argument-order reversal is the primary risk; guard mismatch with assembly can duplicate or omit symbols.

Test/build signals: Softfp builds should link this C path; tests should verify nonzero fill values and alias behavior.
