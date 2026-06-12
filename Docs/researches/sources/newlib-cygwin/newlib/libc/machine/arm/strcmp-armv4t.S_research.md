# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strcmp-armv4t.S

## Purpose
Implements a compact Thumb-1 `strcmp` for ARMv4T-compatible and ARMv6-M-compatible builds where code size or Thumb-only support is preferred over word-at-a-time speed.

## Important APIs/Data Structures
Exports `strcmp`. Inputs are the standard string pointers in `r0` and `r1`; temporary bytes are held in `r2` and `r3`; the return value is the byte difference in `r0`.

## Control Flow
A simple loop loads one byte from each string, exits if the first byte is NUL, advances both pointers, and repeats while bytes match. On exit it subtracts the second byte from the first byte and returns through `bx lr`.

## Dependencies
Depends on Thumb unified syntax, `.arch armv4t`, ARM EABI attributes, and the local `def_fn` macro. It has no helper calls and uses only Thumb-1-friendly instructions.

## Integration Points
Included by the ARM `strcmp.S` selector for Thumb-1 size-oriented or ARMv6-M-compatible cases. It is the libc `strcmp` entry point for those builds.

## Risks
Because it is bytewise, the behavioral risk is low, but unsigned-byte semantics and pointer increment order matter. Build risk is mostly around architecture attributes and using `bx lr` on toolchains that still support very old interworking modes.

## Test/Build Signals
Assemble under Thumb-1 and ARMv6-M configurations. Functional tests should exercise NUL handling, equal strings, unsigned characters above `0x7f`, and mismatches before and after pointer increments.
