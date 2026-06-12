# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memmove.S

Purpose: Implements overlap-safe ARC64 `memmove`.

Important APIs/data structures: Exports `memmove`; `r0` destination/return, `r1` source, `r2` count. Uses pointer-size operations from `sys/asm.h` and feature-specific chunk loads/stores.

Control flow: It compares source and destination ranges to choose backward copy for destructive overlap and forward copy otherwise. ARCH32 without LL64 uses 16-byte chunks; other variants use 32-byte chunks or 128-bit operations, with byte/word tails after chunk loops.

Dependencies: Includes `<sys/asm.h>` and branches on `__ARC64_ARCH32__`, `__ARC64_LL64__`, `__ARC64_ARCH64__`, and `__ARC64_M128__`.

Integration points: Complements `memcpy.S`; built directly by `Makefile.inc`.

Risks: Range comparison and end-pointer arithmetic are the core safety contract; mistakes can corrupt overlapping moves.

Test/build signals: Test forward, backward, exact-overlap, zero-length, and tail sizes around 16/32-byte chunk boundaries.
