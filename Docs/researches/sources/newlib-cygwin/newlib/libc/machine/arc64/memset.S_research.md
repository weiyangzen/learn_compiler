# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memset.S

Purpose: Implements ARC64 `memset` for M128, ARCH32, and ARCH64 configurations.

Important APIs/data structures: Exports `memset`; `r0` destination/return, `r1` byte value, `r2` count. It replicates the byte into wider registers and stores chunks of 64, 32, or 16 bytes depending on available operations.

Control flow: The M128 path writes 64-byte chunks, ARCH32 writes 32-byte chunks, and ARCH64 writes 16-byte chunks. Each path handles remaining bytes using count-bit tests and smaller stores before returning the original destination.

Dependencies: Includes `<sys/asm.h>` and feature macros `__ARC64_M128__`, `__ARC64_ARCH32__`, and `__ARC64_ARCH64__`.

Integration points: Paired with `memset-stub.c`; used by libc callers and compiler-emitted memory set operations.

Risks: Byte replication into long/vector registers and tail masking are correctness-sensitive; zero length must not store.

Test/build signals: Test zero length, values above `0xff`, unaligned destination, and counts across 1, 2, 4, 8, 16, 32, and 64 byte boundaries.
