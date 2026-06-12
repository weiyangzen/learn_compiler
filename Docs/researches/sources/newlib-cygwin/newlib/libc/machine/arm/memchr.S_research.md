# Research: sources/newlib-cygwin/newlib/libc/machine/arm/memchr.S

Purpose: Implements optimized ARM `memchr`, including a NEON vector path and a scalar path for other ARM profiles.

Important APIs/data structures: Exports `memchr`; uses `r0` source/return, `r1` target byte, `r2` count. The NEON path defines vector registers for repeated character, data blocks, masks, and end handling; scalar path uses word-byte test masks.

Control flow: The NEON path handles small strings, aligns/vectorizes large scans, masks tail bytes, and returns the first match or null. The scalar path aligns, scans words with byte-test masks, and resolves the exact matching byte on a fast-path hit.

Dependencies: Includes `arm-acle-compat.h` and `arm_asm.h`; branches on NEON, ARM architecture, profile, endian, and M-profile feature macros.

Integration points: Paired with `memchr-stub.c`; built by `Makefile.inc`.

Risks: Vector tail masking must avoid reporting bytes outside count. Endian-dependent `CHARTSTMASK` changes scalar byte-position detection.

Test/build signals: Test no match, match at first/last byte, small counts, unaligned starts, NEON and non-NEON builds, and big-endian targets.
