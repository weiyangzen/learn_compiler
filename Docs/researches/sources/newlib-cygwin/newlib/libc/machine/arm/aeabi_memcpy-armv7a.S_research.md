# Research: sources/newlib-cygwin/newlib/libc/machine/arm/aeabi_memcpy-armv7a.S

Purpose: Supplies an ARMv7-A unaligned-capable `__aeabi_memcpy` implementation that preserves the AAPCS register-clobber contract.

Important APIs/data structures: Exports `__aeabi_memcpy`, `__aeabi_memcpy4`, and `__aeabi_memcpy8` for the guarded configuration. Uses `r0` destination/return, `r1` source, `r2` count, and saved `r4`/`r5` for doubleword copy loops.

Control flow: It handles tiny copies first, aligns destination, splits aligned and source-misaligned paths, copies large blocks with `ldrd`/`strd`, and finishes with word/byte tails. The aliases branch into specialized alignment assumptions after verifying or adjusting pointers.

Dependencies: Includes `arm-acle-compat.h`; guard must match `aeabi_memcpy.c`: ARMv7-A, unaligned support, and either NEON or non-softfp.

Integration points: Replaces the C wrapper path for configurations where normal `memcpy` might use FP/NEON registers not allowed by AEABI helper rules.

Risks: AAPCS permits clobbering only core volatile registers for this helper; saved-register handling and alignment paths are correctness-critical.

Test/build signals: ARMv7-A builds with unaligned support should assemble this file and pass memcpy alias tests for aligned, unaligned, and small sizes.
