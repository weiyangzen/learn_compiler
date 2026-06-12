# Research: sources/newlib-cygwin/newlib/libc/machine/arc/memset-bs.S

Purpose: Supplies the barrel-shifter ARC `memset` implementation, and for ARC HS also emits `__dummy_memset` so `strncpy` can still reach the `__strncpy_bzero` helper.

Important APIs/data structures: Exports `memset` or `__dummy_memset` plus hidden `__strncpy_bzero`. Registers carry `r0` return/destination, `r1` byte, `r2` count, and `r3` current destination; `__strncpy_bzero` uses `r0` return value, `r2` zero count, and `r3` zero start.

Control flow: The function routes tiny lengths to byte stores, aligns destination when profitable, expands the byte into a word, uses looped word stores for aligned bulk fill, and finishes with byte writes. The `__strncpy_bzero` entry skips normal setup.

Dependencies: Uses `asm.h` and is gated by non-size, non-RF16 builds with `__ARC_BARREL_SHIFTER__` and not `__ARC601__`.

Integration points: `strncpy-bs.S` and `strncpy.S` rely on `__strncpy_bzero` to pad with zeros after a source terminator.

Risks: Dual entry points make register contracts fragile; ARC HS builds deliberately define a dummy symbol to preserve a helper path.

Test/build signals: Verify ARC barrel-shifter builds, symbol visibility for `__strncpy_bzero`, and string tests covering `strncpy` padding.
