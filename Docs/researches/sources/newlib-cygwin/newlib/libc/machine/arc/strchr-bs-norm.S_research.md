# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strchr-bs-norm.S

Purpose: Provides a branch-reduced ARC `strchr` optimized for cores with barrel shifter and `norm`, especially ARC700/ARCEM/ARC HS.

Important APIs/data structures: Exports `strchr`. Inputs are `r0` string pointer and `r1` target character; return is pointer in `r0` or zero. It uses replicated target-byte words and zero-byte detection masks `0x01010101`/rotated high-bit masks.

Control flow: It aligns the string pointer, checks the first possibly unaligned word, then loops word-by-word detecting either NUL or target bytes. Endian-specific blocks use `norm` and bit masks to compute the first matching byte and distinguish a target hit from string termination.

Dependencies: Requires `asm.h`, `__ARC_NORM__`, `__ARC_BARREL_SHIFTER__`, and selected ARC core macros; has little/big-endian code paths.

Integration points: Alternative to `strchr-bs.S`, `strchr.S`, and `strchr-stub.c` depending on target features.

Risks: The byte-position math is endian-sensitive and relies on exact zero-detection idioms.

Test/build signals: Build for norm-capable ARC targets and run `strchr` tests for first byte, unaligned strings, target NUL, absent target, and both endian modes.
