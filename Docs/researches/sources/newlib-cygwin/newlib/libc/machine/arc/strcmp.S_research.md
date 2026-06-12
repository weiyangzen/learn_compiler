# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcmp.S

Purpose: Provides the non-ARC-HS optimized ARC `strcmp` implementation.

Important APIs/data structures: Exports `strcmp` for non-`__ARCHS__` performance builds. The routine uses word-aligned fast paths, zero-byte detection with `0x01010101`, and byte loops for unaligned pointers.

Control flow: It checks combined pointer alignment and branches to byte comparison if needed. The aligned path compares words until a difference or NUL byte appears, then uses endian-specific masking and optional barrel-shifter operations to compute the first differing byte result.

Dependencies: Uses `asm.h`; excluded for size/RF16 and for `__ARCHS__`, which has `strcmp-archs.S`.

Integration points: Selected with `strcmp-archs.S` and `strcmp-stub.c` as part of ARC libc string implementation.

Risks: Multiple byte-isolation paths depend on endian and barrel-shifter availability; early NUL before mismatching later bytes must be preserved.

Test/build signals: Non-HS ARC builds and tests for aligned/unaligned equal strings, prefix strings, and differences in every byte position.
