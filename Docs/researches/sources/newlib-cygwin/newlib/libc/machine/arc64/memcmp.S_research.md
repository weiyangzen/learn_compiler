# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memcmp.S

Purpose: Implements optimized `memcmp` for ARC64 64-bit ABI mode.

Important APIs/data structures: Exports `memcmp` under `__ARC64_ARCH64__`; `r0`/`r1` are buffers, `r2` is count, result in `r0`. It uses four 64-bit comparison pairs and an inequality bitmask in `r13`.

Control flow: Counts above 64 enter a 32-byte chunk loop with staged loads and comparisons. If any pair differs, an indexed branch selects the first differing register pair, then `ffsl` and shifts isolate the first differing byte. Remaining bytes are compared in a byte loop.

Dependencies: Includes `<sys/asm.h>` and requires `__ARC64_ARCH64__`.

Integration points: `memcmp-stub.c` covers ARCH32. The file documents its own loop transformation and branch-index multiplexer.

Risks: The byte loop contains a load in a delay slot noted as possibly beyond `count`; this assumes accessible memory behavior consistent with the target environment. First-difference ordering is critical.

Test/build signals: ARCH64 tests should cover counts around 0, 1, 31, 32, 64, equal buffers, and differences in each byte lane of each 64-bit word.
