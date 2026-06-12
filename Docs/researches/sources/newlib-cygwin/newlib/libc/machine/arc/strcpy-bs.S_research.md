# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strcpy-bs.S

Purpose: Supplies a barrel-shifter `strcpy` for ARC700, ARCEM, and ARC HS targets.

Important APIs/data structures: Exports `strcpy`; uses `r0` destination return, `r1` source, `r2` destination cursor, and word-sized data/mask registers.

Control flow: The function copies bytes until alignment permits word copying, then runs a word loop that stores full words while no NUL is detected. On a detected terminator it uses endian-specific byte-tail logic to finish exactly through the NUL.

Dependencies: Includes `asm.h`; gated by ARC700/ARCEM/ARCHS, `__ARC_BARREL_SHIFTER__`, and non-size/non-RF16 settings.

Integration points: Works with ARC600 and non-barrel variants plus the generic fallback stub.

Risks: `strcpy` has no bounds checking; implementation risk is primarily over-store past the terminator and wrong behavior for unaligned access.

Test/build signals: Feature builds should run `strcpy` tests with strings of lengths 0-8 and varied alignment.
