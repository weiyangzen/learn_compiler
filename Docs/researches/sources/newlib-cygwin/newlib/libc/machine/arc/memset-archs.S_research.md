# Research: sources/newlib-cygwin/newlib/libc/machine/arc/memset-archs.S

Purpose: Provides an ARC HS (`__ARCHS__`) performance implementation of `memset` when size-optimized and RF16 builds are not selected.

Important APIs/data structures: Exports `memset` through `ENTRY`/`ENDFUNC` from `asm.h`. Arguments follow ARC libc convention: `r0` destination/return value, `r1` byte value, `r2` length. The code builds a replicated 32-bit fill word in `r4`/`r5` and optionally uses `std` when `__ARC_LL64__` is available.

Control flow: It returns immediately for zero length, handles lengths up to eight bytes through a byte loop, aligns the destination with byte stores, then writes 64-byte and 32-byte unrolled chunks with write prefetching before finishing remaining bytes.

Dependencies: Depends on `asm.h`, `__ARCHS__`, `__ARC_LL64__`, `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, and `__ARC_RF16__`.

Integration points: Competes with other ARC `memset` variants and the generic C fallback selected by `memset-stub.c`.

Risks: The loop assumes valid writable memory for speculative-sized stores only within requested count; alignment and loop-count arithmetic are the critical correctness points.

Test/build signals: Build only for ARC HS performance configurations; libc string tests for zero length, unaligned destinations, small sizes, and large 32/64-byte multiples are the main signals.
