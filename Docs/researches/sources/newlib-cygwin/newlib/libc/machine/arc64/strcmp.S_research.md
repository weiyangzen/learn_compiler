# Research: sources/newlib-cygwin/newlib/libc/machine/arc64/strcmp.S

Purpose: Provides ARC64 `strcmp` for ARCH32 and ARCH64 modes.

Important APIs/data structures: Exports `strcmp`; inputs are two string pointers and result in `r0`. Uses wide loads, zero-byte detection, xor/equality checks, and byte-position extraction.

Control flow: ARCH32 compares 4-byte groups and ARCH64 compares 8-byte groups, with optional M128 load grouping. The loop stops on either a difference or a NUL byte; then the code isolates the first relevant byte and returns the subtraction result.

Dependencies: Includes `<sys/asm.h>` and depends on `__ARC64_ARCH32__`, `__ARC64_ARCH64__`, and `__ARC64_M128__`.

Integration points: Machine-specific libc string implementation; uses the same constants and macros as the other ARC64 string routines.

Risks: Correctly prioritizing an earlier NUL over later differences is subtle; endian/byte-lane assumptions should be verified for all supported ARC64 modes.

Test/build signals: Test equal strings, prefixes, first-byte differences, differences after several chunks, and NUL in each lane.
