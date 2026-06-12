# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memmove-soft.S

Purpose: Dispatches to the correct assembly `__aeabi_memmove` body for non-softfp ARM builds.

Important APIs/data structures: Defines `ASM_ALIAS` macro using `.thumb_set` or `.set`, then includes `aeabi_memmove-thumb2.S`, `aeabi_memmove-thumb.S`, or `aeabi_memmove-arm.S`.

Control flow: No runtime logic in this file; preprocessing selects an instruction-set-specific implementation when `!__SOFTFP__`.

Dependencies: Depends on `__SOFTFP__`, `__thumb2__`, and `__thumb__`; guard must match `aeabi_memmove.c`.

Integration points: Bridges the C wrapper file and the three assembly implementations so AEABI symbols preserve FP registers.

Risks: Selection order must prefer Thumb-2 over Thumb-1; macro mismatch with C file can break symbol ownership.

Test/build signals: Build non-softfp ARM, Thumb, and Thumb-2 targets and confirm one AEABI memmove implementation is emitted.
