# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/machine/stdlib.h

## Purpose

`machine/stdlib.h` extends PowerPC `<stdlib.h>` with AltiVec allocation APIs and SPE fixed-point conversion APIs.

## Important APIs and Data Structures

Under non-strict ANSI, `__ALTIVEC__` exposes vector allocation declarations, and `__SPE__` exposes signed and unsigned fixed-point `ato*fix*`, `_ato*fix*_r`, `strto*fix*`, and `_strto*fix*_r` declarations for 16-, 32-, and 64-bit widths inside `extern "C"` guards.

## Control Flow

The header is entirely conditional preprocessing. It includes `<sys/types.h>` for fixed-width integer typedefs when SPE declarations are enabled.

## Dependencies

It depends on `__STRICT_ANSI__`, `__ALTIVEC__`, `__SPE__`, `struct _reent`, C++ linkage rules, and source inclusion choices from PowerPC `Makefile.inc`.

## Integration Points

This is the public declaration surface for the PowerPC machine-specific functions implemented by the AltiVec and SPE source sets.

## Risks

If configure conditionals, compiler macros, and header guards disagree, users can see missing prototypes or unresolved symbols. Strict ANSI mode hides all extensions.

## Test and Build Signals

Build signals are prototype visibility matching multilib capabilities. Compile tests should include this header under strict ANSI, AltiVec, SPE, C, and C++ modes.
