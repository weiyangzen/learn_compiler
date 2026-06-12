# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memmove-thumb.S

Purpose: Implements Thumb-1 `__aeabi_memmove`.

Important APIs/data structures: Exports `__aeabi_memmove` plus aliases through the including soft file. Uses Thumb-compatible volatile registers and conditional branches.

Control flow: Performs the same overlap decision as the ARM variant: copy backward when destination lies inside the source range, otherwise copy forward, byte by byte. Returns through `bx lr` when available for the architecture.

Dependencies: Includes `arm-acle-compat.h` and relies on `ASM_ALIAS` from `aeabi_memmove-soft.S`.

Integration points: Selected for `__thumb__` builds that are not Thumb-2 and are not softfp.

Risks: Thumb-1 has limited registers/instructions; branch and return sequences depend on `__ARM_ARCH`.

Test/build signals: Thumb-1 non-softfp builds with overlapping source/destination tests and alias symbol resolution.
