# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memcpy.S

Purpose: Implements ARC64 `memcpy` for 128-bit, ARCH32, and ARCH64 load/store configurations.

Important APIs/data structures: Exports `memcpy`; `r0` is destination/return, `r1` source, `r2` count. Uses post-increment load/store forms, with 64-byte, 32-byte, or 16-byte chunk sizes depending on `__ARC64_M128__`, `__ARC64_ARCH32__`, and `__ARC64_ARCH64__`.

Control flow: The selected variant copies large aligned chunks in an unrolled loop, then handles the remaining bytes through progressively smaller word/halfword/byte copies controlled by bit tests on the count.

Dependencies: Includes `<sys/asm.h>` and depends on ARC64 ABI and M128 feature macros.

Integration points: `memmove.S` has its own overlap-safe logic; `memcpy-stub.c` covers unsupported macro combinations.

Risks: Standard `memcpy` overlap is undefined, so this routine does not protect overlapping ranges. Tail-copy bit sequencing must exactly match count bits.

Test/build signals: Build each feature variant and test counts from 0 through chunk size plus one, unaligned pointers, and return-value preservation.
