# Research: sources/newlib-cygwin/newlib/libc/machine/arm/strlen-thumb2-Os.S

## Purpose
Provides a compact Thumb-2 `strlen` for size-optimized builds where Thumb-2 is available but the larger DSP fast path is not desired.

## Important APIs/Data Structures
Exports `strlen`. It keeps the original pointer in `r0`, a running pointer in `r3`, loaded byte in `r2`, and computes the final length by subtracting pointers.

## Control Flow
The function enters through local prologue macros, advances `r3` one byte at a time using post-indexed `ldrb.w`, loops until NUL, then returns `r3 - original - 1`.

## Dependencies
Depends on `arm-acle-compat.h`, `arm_asm.h`, Thumb-2 syntax, architecture selection macros, and shared `prologue`/`epilogue` helpers.

## Integration Points
Included by `strlen.S` for size-optimized Thumb-2 configurations. It provides the public newlib `strlen` symbol when selected.

## Risks
Risks are mostly build-time: prologue/epilogue macro compatibility, architecture attributes for ARMv6T2 versus ARMv7/M-profile, and avoiding selection together with other `strlen` definitions.

## Test/Build Signals
Build under Thumb-2 size configurations. Runtime tests should cover empty and nonempty strings and validate pointer subtraction on the target ABI.
