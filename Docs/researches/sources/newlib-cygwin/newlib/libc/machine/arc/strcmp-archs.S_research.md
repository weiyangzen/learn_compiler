# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcmp-archs.S

Purpose: Implements an ARC HS (`__ARCHS__`) optimized `strcmp`.

Important APIs/data structures: Exports `strcmp`; inputs are `r0` and `r1` string pointers, result in `r0`. It uses word loads, `0x01010101` zero-byte detection, `ffs`, `swape`, and comparison flags to synthesize negative/positive results.

Control flow: If either pointer is not word-aligned, it uses a byte loop. Otherwise it compares words, first checking for NUL in the first string and then word equality. On mismatch or NUL, it isolates the relevant byte and returns the signed comparison result.

Dependencies: Includes `asm.h`; compiled only for non-size, non-RF16 ARC HS builds.

Integration points: ARCHS-specific counterpart to `strcmp.S`; `strcmp-stub.c` supplies generic fallback.

Risks: Return normalization uses flag-dependent operations and endian swaps; this is vulnerable to subtle signedness or first-different-byte mistakes.

Test/build signals: ARC HS builds plus `strcmp` tests for equal strings, early NUL, unaligned pointers, and first difference in each byte lane.
