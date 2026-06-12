# Research: sources/newlib-cygwin/winsup/cygwin/include/byteswap.h

## Purpose
Exposes public byte-swap macros for 16-, 32-, and 64-bit values.

## Important APIs/Data Structures
The header defines `bswap_16(x)`, `bswap_32(x)`, and `bswap_64(x)` as wrappers around `__bswap_16`, `__bswap_32`, and `__bswap_64`.

## Control Flow
There is no runtime control flow in the header.

## Dependencies
It includes `<bits/byteswap.h>` for the inline implementations.

## Integration Points
Applications include `<byteswap.h>` for glibc-compatible byte-swapping macros.

## Risks
As macros, these names can conflict with user definitions. Behavior depends on the internal inline functions' type widths.

## Test/Build Signals
Compile C and C++ consumers and verify public `bswap_*` macros produce expected values for representative constants.
