# Research: sources/newlib-cygwin/winsup/cygwin/include/bits/endian.h

## Purpose
Defines endian constants for Cygwin's bits-level compatibility headers.

## Important APIs/Data Structures
It defines `__BIG_ENDIAN` as `4321`, `__LITTLE_ENDIAN` as `1234`, and defaults `__BYTE_ORDER` to `__LITTLE_ENDIAN` when not already defined.

## Control Flow
There is no runtime control flow. Conditional macros avoid redefining values supplied by earlier headers.

## Dependencies
The header is self-contained.

## Integration Points
System and compatibility headers include this to test byte order using glibc-style macro names.

## Risks
The default assumes little-endian Cygwin. Any future big-endian target would need a different definition path before this header is included.

## Test/Build Signals
Compile tests should include the header and verify `__BYTE_ORDER == __LITTLE_ENDIAN` on supported Cygwin targets.
