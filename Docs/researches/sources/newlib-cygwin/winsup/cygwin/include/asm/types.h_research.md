# Research: sources/newlib-cygwin/winsup/cygwin/include/asm/types.h

## Purpose
Defines Linux-compatible fixed-width signed and unsigned integer typedefs for Cygwin asm consumers.

## Important APIs/Data Structures
The header exports `__s8`, `__u8`, `__s16`, `__u16`, `__s32`, `__u32`, `__s64`, and `__u64`.

## Control Flow
There is no runtime control flow.

## Dependencies
It includes `<asm/bitsperlong.h>`, though the typedefs here are fixed-width and do not directly use `__BITS_PER_LONG`.

## Integration Points
Linux-compatible headers and code can include this for kernel-style integer names.

## Risks
These typedef names occupy the global namespace expected by Linux compatibility code. Changing signedness or width would break ABI assumptions.

## Test/Build Signals
Compile tests should assert sizes and signedness for all exported typedefs.
