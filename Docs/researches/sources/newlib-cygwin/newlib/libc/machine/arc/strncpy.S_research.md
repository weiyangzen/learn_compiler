# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strncpy.S

Purpose: Implements baseline optimized `strncpy` for ARC601 or non-barrel-shifter ARC targets.

Important APIs/data structures: Exports `strncpy`; uses `r0` destination return, `r1` source pointer, `r2` byte count, and branch macro `BRand` to adapt zero-detection checks.

Control flow: The routine exits for zero count, copies bytewise until alignment allows word handling, loops over words while checking for source NUL, and handles the last partial word. If a NUL occurs before count is exhausted it pads the rest with zero bytes using the `__strncpy_bzero` path.

Dependencies: Includes `asm.h`; selected for non-size/non-RF16 builds with `__ARC601__` or without `__ARC_BARREL_SHIFTER__`.

Integration points: Requires the `memset` assembly helper `__strncpy_bzero`; paired with `strncpy-bs.S` and `strncpy-stub.c`.

Risks: Padding count and destination cursor adjustment around `.Lastword` are high-risk for off-by-one bugs.

Test/build signals: Run `strncpy` tests for all count/source-length relations and for each source/destination alignment modulo four.
