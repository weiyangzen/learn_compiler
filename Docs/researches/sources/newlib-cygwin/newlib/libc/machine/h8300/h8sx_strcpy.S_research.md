# Research: sources/newlib-cygwin/newlib/libc/machine/h8300/h8sx_strcpy.S

## Purpose
Provides an H8SX-only `strcpy` implementation using the `movsd` string-copy instruction.

## Important APIs/Data Structures
Exports `_strcpy` only when `__H8300SX__` is defined. Uses `er0` as destination/result, `er1` as source, and saves `er4-er6`.

## Control Flow
The function saves working registers, copies destination/source into the registers expected by `movsd`, repeatedly executes `movsd` until the instruction branches to the completion label, then returns restoring registers.

## Dependencies
Depends on `setarch.h` for assembler mode and H8SX `movsd` instruction semantics.

## Integration Points
Included by H8 `Makefile.inc`; it self-disables on non-H8SX builds so generic `strcpy` remains available elsewhere.

## Risks
Risks include relying on `movsd` control transfer semantics and preserving the original return value in `er0`. If assembled for non-H8SX accidentally, the file should produce no symbol.

## Test/Build Signals
Build H8SX and non-H8SX variants; runtime `strcpy` tests should validate empty and long strings plus returned destination.
