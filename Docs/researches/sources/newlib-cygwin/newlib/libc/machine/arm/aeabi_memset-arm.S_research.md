# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memset-arm.S

Purpose: Implements ARM-state `__aeabi_memset` for non-softfp configurations.

Important APIs/data structures: Exports `__aeabi_memset` and aliases `__aeabi_memset4`/`__aeabi_memset8`; arguments use AEABI order `r0` destination, `r1` count, `r2` byte value.

Control flow: Builds a repeated fill byte, aligns destination when useful, stores words for bulk ranges, and handles remaining bytes with conditional stores before returning.

Dependencies: Included by `aeabi_memset-soft.S`; uses `ASM_ALIAS`.

Integration points: Avoids delegating to standard `memset` in non-softfp targets where the normal implementation may clobber FP registers outside AEABI helper allowances.

Risks: AEABI argument order differs from C `memset`; using `r1` and `r2` incorrectly would silently corrupt behavior.

Test/build signals: Non-softfp ARM-state builds and tests for values, counts 0-16, and aligned aliases.
