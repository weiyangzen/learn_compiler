# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memset-thumb.S

Purpose: Implements Thumb-1 `__aeabi_memset`.

Important APIs/data structures: Exports `__aeabi_memset` through inclusion by the dispatcher; supports `__aeabi_memset4` and `__aeabi_memset8` aliases. Uses AEABI argument order.

Control flow: Handles small counts with byte stores, aligns destination, expands the byte value, writes word-sized blocks where possible, and finishes with byte tails.

Dependencies: Includes `arm-acle-compat.h` and uses `ASM_ALIAS` from `aeabi_memset-soft.S`.

Integration points: Selected for non-softfp Thumb-1 targets.

Risks: Thumb-1 instruction constraints make the conditional tail paths fragile; return sequence changes with architecture level.

Test/build signals: Thumb-1 non-softfp builds and memset tests for count/alignment combinations.
