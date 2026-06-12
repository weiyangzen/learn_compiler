# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memmove-thumb2.S

Purpose: Implements Thumb-2 `__aeabi_memmove`.

Important APIs/data structures: Exports `__aeabi_memmove` and aligned aliases via the including dispatcher. Uses Thumb-2 instructions while keeping to AEABI volatile-core-register limits.

Control flow: Checks overlap, copies backward for destructive overlap, otherwise copies forward. It uses byte loops and early return for zero length.

Dependencies: Includes `arm_asm.h`, gaining assembler compatibility and feature macros.

Integration points: Chosen by `aeabi_memmove-soft.S` for `__thumb2__` non-softfp builds.

Risks: Must preserve nonvolatile and FP registers even if the normal `memmove` implementation would not.

Test/build signals: Thumb-2 non-softfp builds and overlap tests across small and large lengths.
