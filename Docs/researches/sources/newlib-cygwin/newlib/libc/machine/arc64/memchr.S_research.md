# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/memchr.S

Purpose: Implements ARC64 `memchr` for both ARC64 32-bit and 64-bit ABI modes.

Important APIs/data structures: Exports `memchr`; arguments are pointer in `r0`, byte in `r1`, count in `r2`, return pointer or null in `r0`. Uses `NULL_32DT_1`/high-bit masks from `sys/asm.h` and replicated target-byte words.

Control flow: In ARCH32 mode it scans 16 bytes per loop; in ARCH64 mode it scans 32 bytes per loop using 64-bit or optional 128-bit loads. It xors loaded data with the repeated target byte, applies zero-byte detection, falls back to byte search for tails, and computes the exact match address with `fls`/`ffs`/`xbfu`.

Dependencies: Includes `<sys/asm.h>` and depends on `__ARC64_ARCH32__`, `__ARC64_ARCH64__`, `__ARC64_LL64__`, and `__ARC64_M128__`.

Integration points: Built directly by `arc64/Makefile.inc`; shares null-byte detection idioms with `strlen`, `strcat`, and `strcmp`.

Risks: Tail byte loop performs a delay-slot load pattern that must not expose invalid memory beyond count; exact position math differs between pointer widths.

Test/build signals: ARC64 builds should test zero count, small counts, match at first/last byte of vector chunks, no match, and all ABI feature modes.
