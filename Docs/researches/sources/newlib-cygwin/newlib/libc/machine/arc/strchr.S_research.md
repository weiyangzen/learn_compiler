# Research: sources/newlib-cygwin/newlib/libc/machine/arc/strchr.S

Purpose: Provides a baseline optimized ARC `strchr` for ARC601 or targets without barrel-shifter support.

Important APIs/data structures: Exports `strchr` through `asm.h`. It uses replicated target-byte constants, zero-byte masks, and endian-specific bit selection to return a matching address or null.

Control flow: The routine adjusts for initial misalignment, scans word-sized chunks for target or NUL bytes, and falls into little- or big-endian match handlers. If a string terminator is found before the target, it clears `r0`; otherwise it computes the byte address of the target.

Dependencies: Selected by `__ARC601__` or absence of `__ARC_BARREL_SHIFTER__`, and excluded for size/RF16 builds.

Integration points: Complements barrel-shifter and norm implementations, with `strchr-stub.c` covering generic fallback builds.

Risks: Uses feature-specific instruction sequences for lower-end ARC cores; endian and unaligned access behavior need target validation.

Test/build signals: Build lower-feature ARC targets and test target-at-offsets 0-3, absent target, target equal to NUL, and unaligned strings.
